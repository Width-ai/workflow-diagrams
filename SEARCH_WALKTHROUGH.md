# Search Walkthrough: How a Query Finds Files

This document traces exactly what happens when a query hits the API — from the
HTTP request, through Claude's tool-use loop, down to the line of Python that
decides which files rank highest. Every claim cites the code it comes from, and
the worked examples were produced by running the real scorer against the real
corpus (`Depos for Jeremiah_pages/`, 3,158 page files).

> **One-sentence summary:** Claude chooses the search words; a deterministic
> Python scorer ranks files by counting how many of those words appear in the
> filename (×2) and in the first 5,000 characters of content (×1); Claude then
> reads the top hits and writes the answer. There is no embedding index and no
> precomputed search structure — every search re-reads the files from disk.
>
> **"Glob" and "grep" are labels, not the real tools.** No `glob` pattern is
> ever built from the query, and the `grep`/`rg` programs are never run. "Glob"
> means *exact word match against filename tokens*; "grep" means *Python's `in`
> substring test on the first 5,000 characters*. See
> [section 5](#5-how-glob-and-grep-actually-work) for the full mechanics.

---

## Contents

1. [The two phases](#1-the-two-phases)
2. [Phase A — Ingestion: turning PDFs into searchable files](#2-phase-a--ingestion-turning-pdfs-into-searchable-files)
3. [Phase B — Query time: the request lifecycle](#3-phase-b--query-time-the-request-lifecycle)
4. [The tools Claude can call](#4-the-tools-claude-can-call)
5. [**How "glob" and "grep" actually work**](#5-how-glob-and-grep-actually-work) ← start here if you only read one section
6. [The scoring algorithm, line by line](#6-the-scoring-algorithm-line-by-line)
7. [Worked example: one query, end to end](#7-worked-example-one-query-end-to-end)
8. [Single-folder vs. multi-folder differences](#8-single-folder-vs-multi-folder-differences)
9. [Observed behaviour on the real corpus](#9-observed-behaviour-on-the-real-corpus)
10. [Known weak spots and risks](#10-known-weak-spots-and-risks)
11. [Running and debugging](#11-running-and-debugging)
12. [File map](#12-file-map)

---

## 1. The two phases

```
 OFFLINE (once per corpus)                         ONLINE (once per query)
 ─────────────────────────                         ───────────────────────
 PDF ─► extract_pages*.py ─► page .txt files       POST /query or /query-multi
        (spaCy NER → descriptive filenames)              │
                 │                                       ▼
                 ▼                                  Claude (Sonnet) agent loop, ≤5 rounds
        generate_metadata*.py                            │  find_files / search_files / read_files
        (Haiku → "related_*" header block)               ▼
                 │                                  Python scorer reads files from disk
                 ▼                                       │
        corpus on disk  ◄────────────────────────────────┘
                                                    answer + sources + stats
```

The quality of search at query time depends almost entirely on what the
offline phase put into **filenames** and the **first 5,000 characters** of each
file, because those are the only two things the scorer looks at.

---

## 2. Phase A — Ingestion: turning PDFs into searchable files

### 2.1 Page extraction → descriptive filenames

**Single folder:** `extract_pages.py` (hard-coded to `Matheson deposition.pdf` →
`matheson_deposition_pages/`).
**Multi folder:** `extract_pages_multi.py` walks a case folder, mirrors its tree,
and prefixes every filename with the deposition name.

For each PDF page:

1. Text is extracted with `pdfplumber`; scanned pages fall back to OCR
   (`pytesseract` + `pdf2image`).
2. spaCy (`en_core_web_sm`) runs NER. Entities labelled `PERSON`, `ORG`, `GPE`,
   `LAW` are kept (up to 4), plus the most frequent non-stop-word nouns (up to 3)
   — `extract_pages.py:37-40`.
3. Each token is sanitized: non-alphanumerics → `_`, lowercased
   (`sanitize_token`, `extract_pages.py:59`).
4. The filename is assembled and **truncated to 120 characters**
   (`MAX_FILENAME_LENGTH`, `extract_pages.py:37`).

Resulting filename shapes:

```
Single:  page_077_ariana_arellano_jarelle_cenidoza_s_molly_chuen_durchweiler_people_overtime_employee.txt
Multi:   matheson_deposition__page_077_ariana_arellano_jarelle_cenidoza_s_molly_..._overtime_employee.txt
         └──── prefix ─────┘└┘└──────────────── page portion ──────────────────────────┘
                     double underscore
```

The multi-folder prefix is `sanitize_token(pdf.stem)`
(`extract_pages_multi.py:53`, `_build_prefixed_filename` at `:66`). Truncation is
applied to the *combined* stem, so long prefixes eat into the space for
page-level entities and can cut words mid-token (e.g. `..._report_documen.txt`).

### 2.2 Which PDFs are ingested (multi folder only)

`walk_case_pdfs` (`api/multi_file_utils.py:62`) walks the case folder with
`os.walk(followlinks=False)`, skips hidden files/dirs, and **rejects any PDF whose
lowercased filename contains** `mini`, `invoice`, `exhibit`, `ex.`, `exh.`, or
`r&s` (`_SKIP_SUBSTRINGS`, `:38`). Everything else — including condensed,
linked, rough, and errata versions of the same transcript — is ingested.

### 2.3 Haiku metadata header

`generate_metadata.py` / `generate_metadata_multi.py` send each page to
`claude-haiku-4-5-20251001` with a prompt (`generate_metadata.py:67`) asking for
terms that are **conceptually related but NOT literally on the page**, in three
buckets. The result is **prepended** to the file:

```
<!-- METADATA-START -->
<!-- generated_at: 2026-04-29T17:41:33+00:00 -->
<!-- model: claude-haiku-4-5-20251001 -->
related_topics: staffing allocation and shift management, labor compliance and overtime regulations, ...
related_entities: sunrise assisted living facility, ...
related_concepts: ...
<!-- METADATA-END -->

<original page text>
```

Because it sits at the top, it is always inside the 5,000-char window the scorer
greps, so these "related" terms act as **synonym expansion for the content
score** (they never affect the filename score).

Coverage today:

| Corpus | Pages with metadata |
|---|---|
| `matheson_deposition_pages/` (single) | **0 / 102** |
| `Depos for Jeremiah_pages/` (multi) | **3,115 / 3,158** |

---

## 3. Phase B — Query time: the request lifecycle

### Step 1 — HTTP entry (`api/main.py`)

Two endpoints, same shape:

| Endpoint | Body | Handler | Calls |
|---|---|---|---|
| `POST /query` | `{query, folder_path}` | `main.py:101` | `ask_claude` |
| `POST /query-multi` | `{query, case_root}` | `main.py:200` | `ask_claude_multi` |

Validation: Pydantic rejects empty/whitespace strings and strips them
(`main.py:37-49`, `:164-176`); the handler then returns **400** if the path does
not exist or is not a directory. Errors map as: missing API key → **500**,
Anthropic API failure → **502**, anything else → **500**.

### Step 2 — Build the first message (`api/claude_client.py:198-210`)

```python
messages = [{"role": "user",
             "content": f"Query: {query}\n\nDocument folder: {folder_path}"}]
```

The folder path is given to Claude **as text**. Claude must copy it into its own
tool calls — the server does not inject it.

### Step 3 — The agent loop (`claude_client.py:212-248`)

```python
for _round_num in range(MAX_TOOL_ROUNDS):          # MAX_TOOL_ROUNDS = 5
    response = _call_api(client, messages, model, max_tokens)   # system prompt + TOOLS
    if response.stop_reason == "tool_use":
        for block in response.content:
            if block.type == "tool_use":
                result = execute_tool(block.name, block.input)  # runs sequentially
                # read_files / read_file paths → appended to `sources` (deduped by basename)
                tool_results.append({"type": "tool_result", "tool_use_id": block.id, "content": result})
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": tool_results})
    else:
        return _extract_text(response), sources, stats   # Claude answered
```

Key facts:

- **Model:** `claude-sonnet-4-20250514`, `max_tokens=4096` (`claude_client.py:23-24`).
- **Max 5 rounds.** (`ARCHITECTURE.md` says 10 — that is out of date.) A
  "round" is one API call; Claude may issue several tool calls in one round.
- **Full history is resent every round**, so file contents read in round 2 are
  re-billed as input tokens in rounds 3, 4, 5.
- **Safety limit (`:251-265`):** after 5 tool-using rounds, a final user message
  says "You've reached the maximum number of tool calls…" and the API is called
  once more **with tools removed**, forcing a text answer.
- **Stats** (`QueryStats`, `:88`) count API calls, tool rounds, per-tool call
  counts, and input/output tokens; returned in the response.

### Step 4 — What the system prompt tells Claude to do (`claude_client.py:31`)

1. Call `find_files` with search terms derived from the query (names, topics,
   variations).
2. Call `read_files` to batch-read the top-scoring files.
3. Answer **only** from the documents and cite filenames.
4. Use `search_files` only as a fallback for exact phrases.

So the expected happy path is **2 tool rounds + 1 answer call = 3 API calls**.

### Step 5 — Response

```json
{ "answer": "...", "sources": ["page_077_....txt", ...],
  "stats": {"api_calls": 3, "tool_rounds": 2, "tool_calls": {"find_files": 1, "read_files": 1},
            "input_tokens": ..., "output_tokens": ..., "total_tokens": ...} }
```

`sources` = every file Claude **opened** via `read_file(s)`, in first-read order —
not necessarily the files it cited.

---

## 4. The tools Claude can call

Defined in `api/tools.py` (single) and `api/multi_tools.py` (multi). Same names
and input schemas in both; only descriptions and the directory walk differ.
This is the quick reference; [section 5](#5-how-glob-and-grep-actually-work)
explains the glob/grep mechanics underneath `find_files` and `search_files`.

### `find_files(folder_path, search_terms: list[str], max_results=10)` — the ranker

`tools.py:104` / `multi_tools.py:187`

1. List every `.txt` file: `folder.glob("*.txt")` (single) or
   `folder.rglob("*.txt")` (multi), sorted by path.
2. `" ".join(search_terms)` → passed as one string to the scorer.
3. Returns one line per hit: `[score=N] /full/path/to/file.txt`.

### `search_files(folder_path, search_term: str)` — literal grep

`tools.py:137` / `multi_tools.py:248`

- Case-insensitive **substring** match against the first 5,000 chars of every file.
- Returns *all* matching files (no cap), each with the first matching line
  (≤200 chars). Single-folder returns basenames; multi returns full paths.
- The only tool that can match a multi-word phrase as a unit.

### `read_files(file_paths: list[str])` — fetch content

`tools.py:199` (multi delegates to it)

- Reads up to **10** paths (extra paths silently dropped).
- Each file truncated at **5,000 chars** with a `[truncated…]` marker.
- Output: `### filename\n<content>` sections joined by `---`.
- `read_file` (singular) also exists in the dispatch map but is **not** advertised
  to Claude in `TOOLS`.

---

## 5. How "glob" and "grep" actually work

The docstrings, system prompt, and tool descriptions all describe search as
"glob + grep". This section explains exactly what those two words mean **in this
codebase**, because they do not mean what they mean on a command line.

### 5.0 The short answer

| Term used in the code | What you might assume | What the code actually does |
|---|---|---|
| **"glob"** / "glob score" | Build patterns like `*overtime*` from the query and match filenames | (1) List files with the **fixed** pattern `*.txt`. (2) Split each filename on `_` into words and count how many search terms are **exactly equal** to one of those words. |
| **"grep"** / "grep score" | Run `grep -ri` (regex) over the files | Read the file in Python, take the **first 5,000 chars**, lowercase it, and test `term in text` (a plain **substring** check — no regex, no word boundaries). |

Proof — every glob/regex/subprocess call in `api/`:

```
$ grep -rn "subprocess\|fnmatch\|\.glob(\|\.rglob(\|re\.search\|re\.compile" api/
api/tools.py:152:            for txt_file in sorted(folder.glob("*.txt")):
api/multi_tools.py:271:      for txt_file in sorted(folder.rglob("*.txt"), ...):
api/file_utils.py:46:        _PAGE_PREFIX_RE = re.compile(r"^page_\d+_?")          # strips page_NNN from filenames
api/file_utils.py:49:        _QUERY_SPLIT_RE = re.compile(r"[\s,;:!?\-/\.\(\)\[\]\{\}\"\']+")   # splits query
api/file_utils.py:145:       return sorted(folder.glob("*.txt"))
api/multi_file_utils.py:236: return sorted(root_path.rglob("*.txt"), ...)
```

Every `glob` uses the constant pattern `"*.txt"` — the query never reaches a
glob. The two regexes are only used to **tokenize** text, never to search file
content. There is no `subprocess`, no `fnmatch`, no `re.search`.

### 5.1 Name map: from what Claude calls to the code that runs

There is no tool called `file_search`. Claude sees exactly three tools:

| Tool name Claude calls | Handler (single / multi) | Uses "glob"? | Uses "grep"? | Returns |
|---|---|---|---|---|
| `find_files` | `tools.py:104` / `multi_tools.py:187` | ✅ listing + filename-token score | ✅ substring count (folded into score) | Top N `[score=N] path` lines |
| `search_files` | `tools.py:137` / `multi_tools.py:248` | listing only (`*.txt`) | ✅ single substring test | **Every** matching file + first matching line |
| `read_files` | `tools.py:199` (multi delegates) | ❌ | ❌ | File contents (≤5,000 chars each) |

### 5.2 The "glob" half, step by step

**Step G1 — Listing (a real glob, fixed pattern).**

```python
# single folder — api/file_utils.py:145  (top level only, no recursion)
sorted(folder.glob("*.txt"))

# multi folder — api/multi_file_utils.py:236  (all subfolders, hidden ones included)
sorted(root_path.rglob("*.txt"), key=lambda p: str(p))
```

This produces the candidate list: **every** `.txt` file. Nothing is filtered by
the query at this stage — all 3,158 files in the multi corpus go on to be scored.

**Step G2 — Turn the filename into a set of words** (`_tokenize_filename`,
`file_utils.py:52`):

```
091522_bryan_jarad__page_177_bryan_disney_massachusetts_7_patina_week_overtime_hour.txt
        │ drop ".txt"
        │ strip leading "page_NNN_" (only if the name STARTS with it — multi names don't)
        │ split on "_"   → ["091522","bryan","jarad","","page","177","bryan","disney",...]
        │ lowercase, drop empty strings and pure numbers, dedupe into a set
        ▼
{bryan, jarad, page, disney, massachusetts, patina, week, overtime, hour}
```

**Step G3 — Turn Claude's search terms into a set of words** (`_tokenize_query`,
`file_utils.py:94`). The list is joined with spaces, then split on whitespace and
on `, ; : ! ? - / . ( ) [ ] { } " '`, lowercased, numbers dropped:

```
["follow-up", "U.S.", "'safety procedures'", "2024", "Dr. Reid"]
   → {follow, up, u, s, safety, procedures, dr, reid}
```

Note that `*` is **not** a separator, so a wildcard such as `overtim*` survives as
the literal word `overtim*` — and matches nothing.

**Step G4 — Count exact overlaps** (`file_utils.py:198`):

```python
glob_score = len(query_terms & filename_tokens)     # Python set intersection
```

**How this differs from a real glob** — measured against the Bryan filename above:

| Search term | This code (exact word in set) | Real glob `*term*` |
|---|---|---|
| `overtime` | ✅ match | ✅ match |
| `hour` | ✅ match | ✅ match |
| `hours` | ❌ **no match** (`hour` ≠ `hours`) | ❌ no match |
| `overtim` | ❌ **no match** (partial word) | ✅ match |
| `overtim*` | ❌ no match (`*` is literal) | ✅ match |
| `177` | ❌ **no match** (numbers dropped) | ✅ match |
| `page` | ✅ match (in every multi filename) | ✅ match |

So the "glob" signal is **stricter** than a real glob: whole words only, no
plurals or stems, no wildcards, no page numbers. It is, however, fast — no disk
I/O — and each hit is worth **2 points**.

### 5.3 The "grep" half — there are two different greps

#### Grep #1: inside `find_files` (`_grep_content`, `file_utils.py:76`)

```python
text = filepath.read_text(encoding="utf-8", errors="replace")   # reads the WHOLE file from disk
text = text[:5000].lower()                                       # then keeps only the first 5,000 chars
return sum(1 for term in query_terms if term in text)           # one point per distinct term found
```

- Uses the **same word set** from step G3, so multi-word phrases are already split.
- `term in text` is a **substring** test: no regex, no word boundaries. It is
  *looser* than the filename check:

  ```
  "art"     in "the party started at the hearing"  → True   (inside "party", "started")
  "ear"     in "the party started at the hearing"  → True   (inside "hearing")
  "hour"    in "...worked forty hours..."          → True   (prefix of "hours")
  ```

- Counts **presence, not frequency**: a term found 30 times scores 1.
- The 5,000-char window includes the Haiku `related_*` header at the top of the
  file, so those injected synonyms can earn points here.
- Each hit is worth **1 point**. Final score = `2 × glob_score + grep_score`.

#### Grep #2: the `search_files` tool (`tools.py:137`, `multi_tools.py:248`)

```python
term_lower = search_term.lower()                       # NOT split — the whole string is one needle
for txt_file in sorted(folder.glob("*.txt")):          # rglob in multi
    content = txt_file.read_text(...)[:5000]
    if term_lower in content.lower():                  # substring test
        snippet = first line containing term_lower, stripped, ≤200 chars
        matches.append(f"{name}:\n  {snippet}")
return f"Found in {len(matches)} files:\n\n" + "\n\n".join(matches)
```

- Because the term is not split, this is the **only** way to match a phrase.
  But the phrase must appear on one line with single spaces: transcript lines
  wrap, so `"safety procedures"` split across a line break (`safety\nprocedures`)
  is **not found**.
- **No result cap.** Measured on the multi corpus:

  | `search_files` term | Files matched | Characters sent back to Claude |
  |---|---|---|
  | `objection` | 807 | **257,377** (~64k tokens) |
  | `safety procedures` | 0 | 36 |
  | `overtim*` | 0 (`*` is literal) | 27 |

  A common word can flood Claude's context in one call.
- Single-folder returns **basenames only**; Claude must rebuild the full path
  itself before calling `read_files`. Multi returns full paths.
- No scoring or ranking — files come back in alphabetical path order.

**How these compare with real `grep`:**

| | `grep -ril 'term' dir/` | `search_files` | grep inside `find_files` |
|---|---|---|---|
| Pattern type | regex | literal substring | literal substring, one per word |
| Case | `-i` → insensitive | insensitive (`.lower()`) | insensitive (`.lower()`) |
| Part of file searched | whole file | first 5,000 chars | first 5,000 chars |
| Phrases | yes | yes (same line only) | no — split into words |
| Recursion | `-r` | multi only | multi only |
| Output | file names / lines | every match + first matching line | a number added to the score |
| Implementation | external program | Python loop | Python loop |

### 5.4 What one `find_files` call does on disk

```
find_files(folder, ["ariana arellano", "overtime"], max_results=10)
│
├─ list:   folder.rglob("*.txt")  → 3,158 paths, sorted            (1 directory walk)
├─ terms:  {"ariana", "arellano", "overtime"}
│
├─ for each of the 3,158 files:
│     filename_tokens = split name on "_"                          (no I/O)
│     glob  = |terms ∩ filename_tokens|                            (no I/O)
│     text  = read ENTIRE file, keep first 5,000 chars, lowercase  (1 file read)
│     grep  = count(term in text)
│     score = 2*glob + grep
│
├─ if any score > 0: sort by (-score, path)  else: sort by path (scores all 0)
└─ return top 10 as "[score=N] /path" lines
```

- **No index, no cache.** Every call reads every file; a second `find_files` or a
  `search_files` call reads them all again. Measured: 0.1–0.33 s for 3,158 files.
- **Claude sees only the total score and the path.** It is not told which terms
  matched, or whether they matched the filename or the content. It can judge
  relevance only from the filename text and the number.

### 5.5 What Claude controls and what it doesn't

| Claude chooses | Fixed in code |
|---|---|
| The search words (`search_terms` / `search_term`) | The listing pattern (`*.txt`) |
| `max_results` for `find_files` | How words are split (separators, no stemming) |
| Which tool to call, and how often (≤5 rounds) | The 2× / 1× weights |
| `folder_path` (not validated against the request) | The 5,000-char window |
| Which returned paths to read | Alphabetical tiebreak; zero-match fallback |

Recall depends almost entirely on whether Claude **guesses the exact words that
appear in the filenames**, including tense and plural (`hour` vs `hours`). That
is why the system prompt tells it to "cast a wide net" with many variations.

---

## 6. The scoring algorithm, line by line

All in `api/file_utils.py`; the multi version (`api/multi_file_utils.py:239`)
imports the same helpers and differs only in tiebreak key.

### 6.1 Query → terms (`_tokenize_query`, `:94`)

```python
_QUERY_SPLIT_RE = re.compile(r"[\s,;:!?\-/\.\(\)\[\]\{\}\"\']+")
terms = {raw.lower() for raw in _QUERY_SPLIT_RE.split(query) if raw and not raw.isdigit()}
```

- Splits on whitespace **and** punctuation, including `-` and `.`.
- Result is a **set** — duplicates collapse.
- Pure-number tokens are dropped (so `"2024"` or `"77"` never score).
- No stop-word removal, no stemming.

### 6.2 Filename → tokens (`_tokenize_filename`, `:52`)

```python
stem = Path(filename).stem
stem = re.sub(r"^page_\d+_?", "", stem)     # only strips page_NNN at the very START
tokens = {p.lower() for p in stem.split("_") if p and not p.isdigit()}
```

- Multi-folder names start with the prefix, not `page_`, so the strip does not
  fire — the tokens `page`, the prefix words (`matheson`, `deposition`, `bryan`,
  `jarad`, …) all survive.

### 6.3 Content grep (`_grep_content`, `:76`)

```python
text = filepath.read_text(encoding="utf-8", errors="replace")[:5000].lower()
return sum(1 for term in query_terms if term in text)
```

- **Substring** test (`"art" in "start"` is True).
- Counts each term **once** regardless of frequency.
- Only the first 5,000 characters (which includes the Haiku header).

### 6.4 Combine, sort, cut (`filter_files_by_query`, `:148`)

```python
glob_score = len(query_terms & filename_tokens)   # exact token match
grep_score = _grep_content(filepath, query_terms)
combined   = glob_score * 2 + grep_score
```

- If any file scored > 0: sort by `(-score, filename)` (single) or
  `(-score, full_path)` (multi).
- If **every** file scored 0: return the first `max_results` files in
  alphabetical order (with `score=0`) so Claude still gets *something*.
- Slice to `max_results` (default 10; Claude can override it).

So the maximum possible score for a query with *n* distinct terms is **3n**
(every term in filename and content).

---

## 7. Worked example: one query, end to end

**User query:** *"Did Ariana Arellano work overtime because of understaffing?"*

**Round 1 — Claude calls:**

```json
find_files({"folder_path": "Depos for Jeremiah_pages",
            "search_terms": ["Ariana Arellano", "overtime", "hours", "understaffing"]})
```

**Tokenization:** `"Ariana Arellano overtime hours understaffing"` →
`{ariana, arellano, overtime, hours, understaffing}` (the two-word name is split
into independent terms).

**Scoring two real files:**

| | `matheson_deposition__page_077_ariana_arellano_jarelle_cenidoza_s_molly_chuen_durchweiler_people_overtime_employee.txt` | `091522_bryan_jarad__page_177_bryan_disney_massachusetts_7_patina_week_overtime_hour.txt` |
|---|---|---|
| Filename tokens | arellano, ariana, cenidoza, chuen, deposition, durchweiler, employee, jarelle, matheson, molly, overtime, page, people, s | bryan, disney, hour, jarad, massachusetts, overtime, page, patina, week |
| Filename hits (×2) | ariana, arellano, overtime → **3** | overtime → **1** (`hour` ≠ `hours`: exact match only) |
| Content hits (×1) | ariana, arellano, hours, overtime → **4** | hours, overtime → **2** (`hours` came from the Haiku header: *"work schedule and hours documentation"*) |
| **Score** | 3×2 + 4 = **10** | 1×2 + 2 = **4** |

**Full result distribution across 3,158 files** (took 0.33 s):

```
score 10: 1 file   score 5: 1   score 4: 3   score 3: 9   score 2: 22   score 1: 327   score 0: rest
```

Top 10 returned = 1 + 1 + 3 + 5 of the 9 files tied at score 3. **Which 5 of
those 9 make the cut is decided purely by alphabetical path order.**

**Round 2 — Claude calls** `read_files([...top paths...])`; each file comes back
truncated to 5,000 chars. Those basenames are recorded in `sources`.

**Round 3 — Claude** answers in text (`stop_reason="end_turn"`), citing
`matheson_deposition__page_077_…txt`. Response returns with
`api_calls=3, tool_rounds=2`.

---

## 8. Single-folder vs. multi-folder differences

| Aspect | Single (`/query`) | Multi (`/query-multi`) |
|---|---|---|
| Client | `api/claude_client.py` | `api/multi_claude_client.py` (fork) |
| Tools | `api/tools.py` | `api/multi_tools.py` (fork) |
| File listing | `glob("*.txt")` — top level only | `rglob("*.txt")` — all subfolders |
| Tiebreak | basename | full path |
| Temperature | API default (1.0) | **0.0** |
| System prompt | generic research assistant | explains `prefix__page_NNN` convention; requires per-deposition attribution in answers |
| `search_files` output | basenames | full paths |
| Debug logging | none | `MULTI_TOOLS_DEBUG_LOG` env var → JSONL |

Why forks instead of parameters: `prd.json` declares the single-folder files
**protected / byte-identical**, so the multi pipeline imports shared pieces
(`get_client`, `QueryStats`, errors, tokenizers, `handle_read_files`) and copies
the rest. `tests/test_legacy_unchanged.py` and
`scripts/check_legacy_untouched.sh` enforce this.

---

## 9. Observed behaviour on the real corpus

Measured by running `filter_files_by_query_recursive` over
`Depos for Jeremiah_pages/`.

### 9.1 Massive ties at the cut-off

Query terms `["collision", "opinion", "Meinhard"]`:

```
score 9: 1   score 6: 2   score 4: 73   score 3: 117   score 2: 116   score 1: 770
```

7 slots remained for **73 files tied at score 4**. They were filled
alphabetically, so a page from `091522_bryan_jarad…` beats an equally-scored
page from `jon_landerville…` or `james_joseph_reid…` purely because `0` sorts
before `j`. This is a major source of "why didn't it find X?" variance.

### 9.2 The same testimony is ingested several times

Most depositions exist in several forms, all ingested:

```
Reid, James Joseph M.D., Vol. 2:   _condensed (59)   plain (125)   _linked (125)
Reid, James MD:                    _condensed (101)  plain (231)   _linked (231)
Landerville, Jon:                  _condensed (71)   plain (161)   _linked (161)
Ottaway, Joanne:                   full_size p1/p2, condensed p1/p2/combined, rough, errata ×2
Richmond / Nikravan:               full_size, condensed, rough_steno, errata
```

Effects:

- Duplicate hits consume top-10 slots (in the example above, ranks 2 and 3 were
  the same page 80 from `…vol_2` and `…vol_2_linked`).
- Condensed pages pack ~4 transcript pages per file, so they match more distinct
  terms and tend to outrank full-size pages.
- **339 files exceed 5,000 chars** (max 6,604); everything past the cut is
  invisible to both scoring and `search_files`, and is truncated by `read_files`.

### 9.3 Deponent names boost a whole deposition uniformly

The prefix (e.g. `jon_landerville_01_28_2025`) is in every filename of that
deposition, and the name usually appears in the page header too. Including
`landerville` in search terms adds ~+3 to all ~390 Landerville pages — useful
for steering *to* a deposition, useless for choosing *which page*.

### 9.4 OCR noise occupies the window

Many pages begin with hundreds of characters of line numbers and timestamps
(`10: 10: 10: … 26: 27: …`). This consumes part of the 5,000-char grep window
without contributing searchable words.

---

## 10. Known weak spots and risks

**Ranking quality**

| Issue | Where | Consequence |
|---|---|---|
| No term weighting (IDF) | `file_utils.py:91, 198` | `opinion` (in 1000s of files) counts the same as `meinhard` (in a few) |
| Presence, not frequency | `file_utils.py:91` | A page mentioning "overtime" 30× = one mentioning it once |
| Phrases are split | `tools.py:120` + `_tokenize_query` | `"safety procedures"` → `safety`, `procedures` independently |
| Exact filename match, substring content match | `:198` vs `:91` | `hours` ≠ `hour` in filenames; `art` matches "start" in content |
| Truncated filename tokens | `extract_pages.py:37` | `documen`, `washing` can never match a filename query |
| Alphabetical tiebreak | `file_utils.py:213`, `multi_file_utils.py:330` | Ties resolved by folder name, not relevance |
| Zero-match fallback | `file_utils.py:214-216` | Returns 10 arbitrary files; Claude may read irrelevant pages |
| 5,000-char window | `file_utils.py:76`, `tools.py:156, 189` | Tail of long pages is unsearchable and unreadable |

**Correctness / safety**

- **No path sandbox.** `folder_path` in tool calls is chosen by Claude, and
  `read_files` will open any absolute path on the host (`tools.py:178`). Text
  inside a document could in principle prompt-inject Claude into reading
  unrelated files.
- **`sources` overstates citations** — it includes any path passed to
  `read_files`, even ones that errored or were irrelevant.
- **Performance is O(files) per call** — each `find_files` re-reads every file
  (0.1–0.3 s for 3,158 files today; grows linearly, no cache).

**Highest-leverage improvements (in order)**

1. Deduplicate transcript variants at ingestion (or collapse by deposition +
   page at search time).
2. Replace the alphabetical tiebreak with term frequency, or switch the scorer
   to BM25 (IDF + TF + length normalization).
3. Strip OCR line-number noise before writing page files.
4. Constrain tool paths to the requested root.

---

## 11. Running and debugging

### Start the server

```bash
# ANTHROPIC_API_KEY must be set (a .env file is auto-loaded by api/main.py)
uv run serve                                   # pyproject: serve = "api.serve:main"
# or
uv run uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```

### Query

```bash
curl -s -XPOST localhost:8000/query \
  -H 'content-type: application/json' \
  -d '{"query":"What overtime did Ariana work?","folder_path":"matheson_deposition_pages"}'

curl -s -XPOST localhost:8000/query-multi \
  -H 'content-type: application/json' \
  -d '{"query":"What did Landerville say about safety procedures?","case_root":"Depos for Jeremiah_pages"}'
```

### See what Claude searched for (multi only)

```bash
MULTI_TOOLS_DEBUG_LOG=tool_calls.log uv run serve
# each tool call appends one JSON line: tool, args (search terms), top results + scores
tail -f tool_calls.log
```

### Run the scorer directly, without Claude

Useful for testing how search terms rank without spending API tokens:

```python
from api.multi_file_utils import list_text_files_recursive, filter_files_by_query_recursive

files = list_text_files_recursive("Depos for Jeremiah_pages")
for r in filter_files_by_query_recursive(files, "ariana arellano overtime hours", max_files=10):
    print(r["score"], r["filename"])
```

### Rebuild a corpus

```bash
# single PDF (hard-coded input/output paths)
uv run --with pdfplumber --with spacy --with pytesseract --with pdf2image --with Pillow python extract_pages.py
uv run python generate_metadata.py matheson_deposition_pages

# case folder
uv run python extract_pages_multi.py "Depos for Jeremiah"   # writes "Depos for Jeremiah_pages/"; --output-dir, --yes
uv run python generate_metadata_multi.py "Depos for Jeremiah_pages"   # pre-flight cost prompt; --yes to skip
```

### Tests

```bash
uv run pytest tests/
```

---

## 12. File map

| File | Role in search |
|---|---|
| `api/main.py` | FastAPI app; `/query`, `/query-multi`, `/health`; validation + error mapping |
| `api/serve.py` | `serve` console-script entry (uvicorn) |
| `api/claude_client.py` | Agent loop, system prompt, model config, `QueryStats`, error types |
| `api/multi_claude_client.py` | Multi-folder fork of the loop (temperature 0, attribution prompt) |
| `api/tools.py` | Tool schemas + handlers (`find_files`, `search_files`, `read_files`) |
| `api/multi_tools.py` | Recursive tool handlers + debug logging |
| `api/file_utils.py` | **The scorer**: tokenizers, grep, `filter_files_by_query` |
| `api/multi_file_utils.py` | PDF walker + recursive scorer (reuses `file_utils` helpers) |
| `extract_pages.py` / `extract_pages_multi.py` | PDF → page `.txt` with NER filenames |
| `generate_metadata.py` / `generate_metadata_multi.py` | Haiku "related terms" header |
| `ARCHITECTURE.md` | Older flow diagram (note: says 10 rounds; code uses 5) |
| `search_behavior_notes.md` | Notes on the glob/grep naming vs. actual implementation |
