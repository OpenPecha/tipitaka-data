# Tipitaka APK Database Documentation

## Overview

The APK contains **8 SQLite databases** that together form a complete Pali Tipitaka (Buddhist canon) application with full-text search, multiple dictionaries, grammatical inflection tables, word splitting, and the full text corpus.

---

## Database Summary

| # | Database | Purpose | Tables | Key Data |
|---|----------|---------|--------|----------|
| 1 | `fts_tipitaka.db` | Full-text search index | 7 | 522,747 text segments |
| 2 | `cstpali.db` | Full book HTML content | 2 | 8,967 HTML files (zlib compressed) |
| 3 | `dpd_tipitakapali.db` | Digital Pali Dictionary (DPD) | 436 | Word definitions with rich HTML |
| 4 | `dpd_inflection_tipitakapali.db` | DPD inflection/declension tables | 437 | Grammatical forms for each word |
| 5 | `dpd_synonyms_tipitakapali.db` | DPD synonym lookup | 357 | Word-to-synonym mappings |
| 6 | `dpd_splitter_tipitakapali.db` | Sandhi/compound word splitter | 654 | Compound word decompositions |
| 7 | `abhidhan_tipitakapali.db` | Abhidhana dictionary (Myanmar/Burmese) | 298 | Pali-to-Myanmar definitions |
| 8 | `ptsped2015ed_tipitakapali.db` | PTS Pali-English Dictionary (2015 ed.) | 285 | Pali-to-English definitions |

---

## 1. `fts_tipitaka.db` — Full-Text Search Index

**Purpose**: Contains the actual Tipitaka text broken into searchable segments. This is the core text corpus.

**Main table**: `pn` (FTS5 virtual table)

| Column | Type | Description |
|--------|------|-------------|
| `path` | TEXT | Location identifier: `{bookcode}@{filename}@{paragraph}` |
| `cont` | TEXT | The actual Pali text content (plain text) |

**Path format**: `11@vin01m.mul0@k1`
- `11` = Book/collection number prefix
- `vin01m.mul0` = Source file identifier (e.g., Vinaya, book 1, mula)
- `k1` = Paragraph/section number within that file

**Row count**: 522,747 segments

**Path prefix distribution** (collection codes):
| Prefix | Rows | Likely Collection |
|--------|------|-------------------|
| 48 | 120,618 | Commentaries/sub-commentaries |
| 26 | 85,207 | Aṭṭhakathā (commentaries) |
| 16 | 85,169 | Sutta Piṭaka |
| 17 | 52,537 | Sutta Piṭaka (continued) |
| 31 | 45,874 | Abhidhamma/commentaries |
| 37 | 29,422 | Additional texts |
| 11 | 15,392 | Vinaya Piṭaka |

**Sample data**:
```
path: 11@vin01m.mul0@k1
cont: Namo tassa bhagavato arahato sammāsambuddhassa

path: 11@vin01m.mul0@k5
cont: 1. Tena samayena buddho bhagavā verañjāyaṃ viharati...
```

**How to query**:
```sql
-- Full-text search
SELECT path, cont FROM pn WHERE pn MATCH 'buddha';

-- Get all text from a specific book
SELECT path, cont FROM pn WHERE path LIKE '11@vin01m.mul0%' ORDER BY path;
```

---

## 2. `cstpali.db` — Full Book HTML Content

**Purpose**: Stores the complete HTML rendering of each book in the Chaṭṭha Saṅgāyana Tipiṭaka.

**Main table**: `html_files`

| Column | Type | Description |
|--------|------|-------------|
| `filename` | TEXT (PK) | File path, e.g. `book/vin01m.mul.html` |
| `content` | BLOB | **zlib-compressed** HTML content |
| `mime_type` | TEXT | Always `text/html` |

**Row count**: 8,967 files

**Filename patterns**:
- `book/vin01m.mul.html` — Vinaya, mūla (root text)
- `book/abh01a.att.html` — Abhidhamma, aṭṭhakathā (commentary)
- `book/abh01t.tik.html` — Abhidhamma, ṭīkā (sub-commentary)
- `attha.html`, `index_pc.html` — App navigation/index pages

**IMPORTANT**: Content is zlib-compressed. To read in Python:
```python
import sqlite3, zlib
conn = sqlite3.connect('cstpali.db')
row = conn.execute("SELECT content FROM html_files WHERE filename='book/vin01m.mul.html'").fetchone()
html = zlib.decompress(row[0]).decode('utf-8')
```

**Cannot be read directly in DBeaver** — will show as binary blobs.

---

## 3. `dpd_tipitakapali.db` — Digital Pali Dictionary

**Purpose**: The main dictionary with rich HTML definitions for every Pali word. This is the [Digital Pali Dictionary (DPD)](https://digitalpalidictionary.github.io/).

**Table structure**: ~436 tables, each named by 2-3 character prefix + `z` suffix (e.g., `abz`, `acz`, `adz`, `misc`). Words are sharded across tables by their starting letters.

**Schema** (same for all tables):

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Auto-increment primary key |
| `word` | TEXT | The Pali headword (lookup key) |
| `defi` | TEXT | Rich HTML definition |

**Definition format**: Complex HTML containing:
- **JSON metadata** embedded at start: `@{"id":7174,"lemma":"ababa_1","family_sets":["names of hells"]}@`
- **Word class & meaning**: `<div class=dpd>masc. (comm) part of the Avīci hell...</div>`
- **Grammar details**: Part of speech, Sanskrit cognate, IPA pronunciation
- **Examples**: Pali text with sutta references
- **Declension links**: References to inflection tables
- **Interactive elements**: Audio playback, feedback buttons

**Sample**:
```
word: ababa
defi: @{"id":7174,"lemma":"ababa_1","family_sets":["names of hells"]}@
      <section class=dp9>
        <span class=p1w>ababa 1</span>
        <div class=dpd>
          <p>masc. (comm) part of the Avīci hell where one must stay
          an ababa-count in duration ✔</p>
        </div>
        [grammar table, examples, declension links...]
      </section>
```

**How to query**:
```sql
-- Search across all tables (example for words starting with 'ab')
SELECT word, defi FROM abz WHERE word = 'ababa';

-- To search all words, you'd need to query across all ~436 tables
```

---

## 4. `dpd_inflection_tipitakapali.db` — Inflection/Declension Tables

**Purpose**: Grammatical inflection tables for every dictionary entry. Shows all noun declensions and verb conjugations.

**Table structure**: Same sharding as DPD (~437 tables).

**Schema**:

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Auto-increment primary key |
| `word` | TEXT | Lemma with sense number (e.g., `ababa_1`) |
| `defi` | TEXT | HTML inflection table |

**Definition format**: Full HTML declension/conjugation tables showing:
- All grammatical cases (nom, acc, instr, dat, abl, gen, loc, voc)
- Singular and plural forms
- Gray text for forms not found in any Pali corpus
- The declension pattern (e.g., "like dhamma")

**Sample**:
```
word: ababa_1
defi: <p class='heading'><b>ababa ¹</b> is <b>a masc</b> declension (like <b>dhamma</b>)</p>
      <table class='inflection'>
        <tr><th>nom</th><td>ababo</td><td>ababā</td></tr>
        <tr><th>acc</th><td>ababaṃ</td><td>ababe</td></tr>
        ...
      </table>
```

---

## 5. `dpd_synonyms_tipitakapali.db` — Synonym Lookup

**Purpose**: Maps each Pali word to its related/synonym forms for cross-referencing.

**Tables**: ~357 sharded tables + a `synonyms` table.

**Schema for letter tables**:

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `word` | TEXT | Base word |
| `synonym` | TEXT | Related form or synonym |

**Sample**:
```
word: a       → synonym: abbreviations
word: ababa   → synonym: ababato
word: ababa   → synonym: ababaṁ
```

**Use case**: When a user looks up a word, find all related forms.

---

## 6. `dpd_splitter_tipitakapali.db` — Compound Word Splitter

**Purpose**: Splits Pali sandhi (compound words) into their component parts. Essential for reading Pali text where words merge together.

**Tables**: ~654 sharded tables (including `z`-prefixed tables for compound splits).

**Schema**:

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `word` | TEXT | The compound/sandhi form |
| `defi` | TEXT | Split components using `+` separator |

**Format**: `component1+component2@alternative_split`

**Sample**:
```
word: abhiramatīti    → defi: abhiramati+iti@abhiramatī+iti
word: abhisambuddhoti → defi: abhisambuddho+iti
word: abhinandunti    → defi: abhinanduṃ+iti
```

---

## 7. `abhidhan_tipitakapali.db` — Abhidhana Dictionary (Myanmar/Burmese)

**Purpose**: Pali-to-Myanmar (Burmese script) dictionary. Contains definitions in Myanmar language.

**Tables**: ~298 sharded tables + `misc` table.

**Schema**:

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `word` | TEXT | Pali headword |
| `defi` | TEXT | HTML definition in Myanmar/Burmese |

**HTML structure**:
- `<p class="word">` — The word in Myanmar script
- `<div class="viggaha">` — Word analysis/etymology
- `<div class="definition">` — Myanmar definition
- `<p class="reference">` — Source reference (e.g., `တိပိ၊၁၊၁`)

---

## 8. `ptsped2015ed_tipitakapali.db` — PTS Pali-English Dictionary

**Purpose**: The Pali Text Society's Pali-English Dictionary (2015 edition). The standard academic Pali-English reference.

**Tables**: ~285 sharded tables.

**Schema**:

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `word` | TEXT | Pali headword |
| `defi` | TEXT | HTML definition in English |

**HTML format**: Simpler than DPD — standard dictionary format with:
- Bold headword
- Etymology in brackets: `[a + baddha]`
- Definition text
- Source abbreviations: `Snp`, `It`, `SN`, etc.

**Sample**:
```
word: abaddha
defi: <b>Abaddha</b> <i>[a + baddha]</i> not tied, unbound, unfettered
      <b>Snp</b> 39 (<i>v.l.</i> and <b>Nidd</b> II <i>a bandha</i>...)
```

---

## Key Design Pattern: Table Sharding

All dictionary databases use the same pattern:
- Words are distributed across **hundreds of small tables** named by their first 2-3 letters + `z` suffix
- e.g., words starting with "ab" go in table `abz`, words starting with "ca" go in `caz`
- A `misc` table catches edge cases
- Each table has identical schema: `(id, word, defi)`

**This is the reason the data looks "strange" in DBeaver** — instead of one big table, there are hundreds of small ones.

---

## Data Extraction Strategy

To consolidate this data for use in another app, you would want to:

1. **Merge sharded tables** — Combine all letter tables into single unified tables per database
2. **Parse HTML definitions** — Extract structured data from HTML `defi` fields (especially the JSON metadata in DPD)
3. **Decompress cstpali** — Run zlib decompression on all HTML content
4. **Normalize the FTS data** — Parse the `path` field into structured columns (collection, book, section)
5. **Link across databases** — The `word` field is the common key across all dictionaries

### Recommended unified schema:

```sql
-- Core text
CREATE TABLE tipitaka_text (
    id INTEGER PRIMARY KEY,
    collection TEXT,     -- e.g. 'vinaya', 'sutta', 'abhidhamma'
    book_code TEXT,      -- e.g. 'vin01m.mul0'
    section TEXT,        -- e.g. 'k1'
    content TEXT,        -- plain Pali text
    original_path TEXT   -- original path for reference
);

-- Unified dictionary
CREATE TABLE dictionary (
    id INTEGER PRIMARY KEY,
    word TEXT NOT NULL,
    dpd_definition TEXT,      -- from dpd_tipitakapali
    dpd_metadata JSON,        -- extracted JSON from DPD
    pts_definition TEXT,       -- from ptsped (English)
    myanmar_definition TEXT,   -- from abhidhan (Burmese)
    inflection_html TEXT,      -- from dpd_inflection
    INDEX idx_word (word)
);

-- Synonyms
CREATE TABLE synonyms (
    word TEXT,
    synonym TEXT,
    INDEX idx_word (word)
);

-- Compound splits
CREATE TABLE compound_splits (
    compound TEXT,
    components TEXT,        -- e.g. 'abhiramati+iti'
    INDEX idx_compound (compound)
);

-- Full book HTML
CREATE TABLE books (
    filename TEXT PRIMARY KEY,
    html_content TEXT,     -- decompressed HTML
    mime_type TEXT
);
```
