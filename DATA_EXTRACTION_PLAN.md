# Tipitaka Data Extraction & Relationship Mapping Plan

## 1. How the Data is Structured (What We Found)

### The Naming Convention (KEY to everything)

Every text follows a strict naming pattern that encodes its relationships:

```
vin01m.mul   ← Vinaya, Book 01, Mūla (root text)
vin01a.att   ← Vinaya, Book 01, Aṭṭhakathā (commentary)
vin01t1.tik  ← Vinaya, Book 01, Ṭīkā 1 (sub-commentary)
vin01t2.tik  ← Vinaya, Book 01, Ṭīkā 2 (sub-commentary)
```

**Breaking it down:**
| Part | Meaning | Examples |
|------|---------|---------|
| `vin` | Collection = Vinaya | `vin`, `s01`-`s05` (Sutta nikayas), `abh` (Abhidhamma) |
| `01` | Book number within collection | `01`, `02`, etc. |
| `m` / `a` / `t` | Text layer: **m**ūla, **a**ṭṭhakathā, **t**īkā | Always one letter |
| `.mul` / `.att` / `.tik` | File type suffix (same info, redundant) | |

### The Three Layers of Text

```
Layer 1: MŪLA (Root Text)        → FTS prefix 1x (11-17)  → 184,530 segments
Layer 2: AṬṬHAKATHĀ (Commentary) → FTS prefix 2x (21-27)  → 118,938 segments
Layer 3: ṬĪKĀ (Sub-commentary)   → FTS prefix 3x (31-37)  → 98,661 segments
Layer 4: OTHER (extra texts)      → FTS prefix 48          → 120,618 segments
```

### The Second Digit = Collection

| Code | Mūla | Aṭṭhakathā | Ṭīkā | Collection |
|------|------|-------------|-------|------------|
| x1 | 11 | 21 | 31 | Vinaya Piṭaka |
| x2 | 12 | 22 | 32 | Dīgha Nikāya |
| x3 | 13 | 23 | 33 | Majjhima Nikāya |
| x4 | 14 | 24 | 34 | Saṃyutta Nikāya |
| x5 | 15 | 25 | 35 | Aṅguttara Nikāya |
| x6 | 16 | 26 | 36 | Khuddaka Nikāya (part 1) |
| x7 | 17 | 27 | 37 | Abhidhamma Piṭaka |

### How Commentary References Root Text

In the HTML, the commentary uses `<span class="bld">` (bold) to **quote the root text phrase** it is commenting on. This is the traditional Pali commentarial style:

```
Commentary paragraph k5:
"Vuttattā **tena samayena buddho bhagavā**tiādīnaṃ atthavaṇṇanaṃ karissāmi"

Translation: "Because [it was] said '**At that time the Buddha, the Blessed One**' etc.,
I will explain the meaning..."
```

The bold text = the exact phrase from the root text being commented upon.

### Paragraph-Level Segmentation

Each chapter is segmented into paragraphs with IDs: `k1`, `k2`, `k3`, etc.

**FTS path format**: `{collection_code}@{bookcode}.{chapter}@k{paragraph}`

Example: `11@vin01m.mul0@k5` = Vinaya mūla, book 1, chapter 0, paragraph 5

---

## 2. The Relationship Problem

### What relationships exist?

```
ROOT TEXT (vin01m)
    ├── COMMENTARY (vin01a) — explains root text phrase by phrase
    │       └── SUB-COMMENTARY (vin01t1, vin01t2) — explains the commentary
    └── DICTIONARY — word-level definitions (dpd, pts, abhidhan)
```

### What's explicitly stored vs. what needs inference?

| Relationship | Stored? | How? |
|-------------|---------|------|
| Book → Collection | ✅ Yes | Encoded in filename (vin=Vinaya, s01=DN, etc.) |
| Root ↔ Commentary ↔ Ṭīkā | ✅ Yes | Same base code: `vin01m` / `vin01a` / `vin01t` |
| Root paragraph → Commentary paragraph | ❌ No direct link | Commentary quotes root text in bold (`bld` class) |
| Word → Dictionary definition | ✅ Yes | Word text matches across dictionary DBs |
| Word → Inflected forms | ✅ Yes | Synonym and inflection tables |
| Compound word → Components | ✅ Yes | Splitter DB |

### The Hard Part: Paragraph-Level Alignment

The commentary does NOT have a 1:1 paragraph mapping to root text. Instead:
- Commentary paragraph k5 might comment on root paragraphs k5-k8
- The link is through the **bold quoted text** in the commentary
- This is how traditional Pali commentaries work — they quote a phrase, then explain it

---

## 3. Proposed Data Model

### Option A: Pragmatic (Keep it simple, retain everything)

```sql
-- ============================================
-- CORE TABLES
-- ============================================

-- The Tipitaka structure (collections, books)
CREATE TABLE collections (
    id TEXT PRIMARY KEY,           -- 'vin', 'dn', 'mn', 'sn', 'an', 'kn', 'abh'
    name_pali TEXT,                -- 'Vinayapiṭaka'
    name_english TEXT,             -- 'Basket of Discipline'
    pitaka TEXT                    -- 'vinaya', 'sutta', 'abhidhamma'
);

-- Books within each collection
CREATE TABLE books (
    id TEXT PRIMARY KEY,           -- 'vin01', 's0101', 'abh01'
    collection_id TEXT REFERENCES collections(id),
    book_number INTEGER,
    title_pali TEXT,               -- from HTML <title> tag
    title_english TEXT
);

-- The three text layers for each book
CREATE TABLE text_layers (
    id TEXT PRIMARY KEY,           -- 'vin01m', 'vin01a', 'vin01t1'
    book_id TEXT REFERENCES books(id),
    layer_type TEXT,               -- 'mula', 'atthakatha', 'tika'
    layer_number INTEGER DEFAULT 1,-- for multiple tikas (t1, t2)
    fts_prefix TEXT,               -- '11', '21', '31' etc.
    source_filename TEXT           -- 'book/vin01m.mul.html'
);

-- ============================================
-- TEXT CONTENT
-- ============================================

-- Every paragraph of text (from FTS database)
CREATE TABLE segments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    text_layer_id TEXT REFERENCES text_layers(id),
    chapter_number INTEGER,        -- 0, 1, 2, etc.
    paragraph_id TEXT,             -- 'k1', 'k2', etc.
    paragraph_number INTEGER,      -- 1, 2, etc.
    content_plain TEXT,            -- plain text (from FTS)
    content_html TEXT,             -- rich HTML (from cstpali, decompressed)
    css_class TEXT,                -- 'bodytext', 'gatha1', 'subhead', etc.
    original_path TEXT,            -- '11@vin01m.mul0@k5'

    UNIQUE(text_layer_id, chapter_number, paragraph_id)
);

-- ============================================
-- RELATIONSHIPS (the key part)
-- ============================================

-- Book-level: root ↔ commentary ↔ tika
-- (Already encoded in text_layers table via book_id)

-- Paragraph-level: commentary quotes of root text
CREATE TABLE commentary_references (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    commentary_segment_id INTEGER REFERENCES segments(id),
    quoted_text TEXT,               -- the bold text from commentary
    root_segment_id INTEGER REFERENCES segments(id),  -- matched root paragraph (if found)
    match_confidence REAL,          -- 0.0 to 1.0
    match_method TEXT               -- 'exact', 'fuzzy', 'manual'
);

-- ============================================
-- DICTIONARY DATA
-- ============================================

CREATE TABLE dictionary_entries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    word TEXT NOT NULL,
    source TEXT NOT NULL,           -- 'dpd', 'pts', 'abhidhan'

    -- DPD-specific fields (parsed from JSON)
    lemma TEXT,                     -- 'ababa_1'
    dpd_id INTEGER,
    pos TEXT,                       -- 'masc', 'nt', 'verb', etc.
    meaning_english TEXT,           -- extracted clean meaning
    family_sets TEXT,               -- JSON array

    -- Raw definition (for all sources)
    definition_html TEXT,           -- original HTML
    definition_plain TEXT,          -- stripped text

    -- PTS-specific
    etymology TEXT,                 -- '[a + baddha]'

    INDEX idx_word (word),
    INDEX idx_lemma (lemma)
);

-- Inflection forms
CREATE TABLE inflections (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    lemma TEXT,                     -- 'ababa_1'
    inflection_html TEXT,           -- full HTML table
    declension_pattern TEXT,        -- 'like dhamma'
    gender TEXT,                    -- 'masc', 'nt', 'fem'
    INDEX idx_lemma (lemma)
);

-- Synonyms and related forms
CREATE TABLE word_relations (
    word TEXT NOT NULL,
    related_word TEXT NOT NULL,
    relation_type TEXT DEFAULT 'synonym',
    INDEX idx_word (word)
);

-- Compound word splits
CREATE TABLE compound_splits (
    compound_word TEXT NOT NULL,
    components TEXT NOT NULL,       -- 'abhiramati+iti'
    alternative TEXT,               -- alternative split if exists
    INDEX idx_compound (compound_word)
);

-- ============================================
-- FULL BOOK HTML (optional, for rendering)
-- ============================================

CREATE TABLE book_html (
    filename TEXT PRIMARY KEY,
    html_content TEXT,              -- decompressed HTML
    html_type TEXT                  -- 'book', 'chapter', 'index'
);
```

### Option B: Graph-Based (Maximum relationship tracking)

If you want more sophisticated relationships (e.g., for a knowledge graph), add:

```sql
-- Generic relationship table
CREATE TABLE relationships (
    id INTEGER PRIMARY KEY,
    source_type TEXT,       -- 'segment', 'book', 'word'
    source_id TEXT,
    target_type TEXT,
    target_id TEXT,
    relationship TEXT,      -- 'comments_on', 'sub_comments_on', 'quotes', 'defines', 'translates'
    metadata JSON,
    INDEX idx_source (source_type, source_id),
    INDEX idx_target (target_type, target_id)
);
```

---

## 4. Data We Can Extract vs. What Needs Work

### ✅ Easy to Extract (automated)
| Data | Source | Method |
|------|--------|--------|
| All Pali text segments | `fts_tipitaka.db` → `pn` table | Direct copy, parse path |
| Book hierarchy & structure | Filename conventions | Parse with regex |
| Root ↔ Commentary ↔ Ṭīkā mapping (book level) | Filename: `vin01m` ↔ `vin01a` ↔ `vin01t` | Name matching |
| Dictionary entries (DPD) | `dpd_tipitakapali.db` | Merge sharded tables, parse JSON+HTML |
| Dictionary entries (PTS English) | `ptsped2015ed_tipitakapali.db` | Merge sharded tables |
| Dictionary entries (Myanmar) | `abhidhan_tipitakapali.db` | Merge sharded tables |
| Word inflections | `dpd_inflection_tipitakapali.db` | Merge sharded tables |
| Synonyms | `dpd_synonyms_tipitakapali.db` | Merge sharded tables |
| Compound word splits | `dpd_splitter_tipitakapali.db` | Merge sharded tables |
| HTML content | `cstpali.db` | zlib decompress |
| CSS classes (text type markers) | HTML paragraphs | Parse HTML |

### ⚠️ Needs Processing (algorithmic)
| Data | Challenge | Approach |
|------|-----------|----------|
| Commentary → Root paragraph linking | Bold text matching | Extract `bld` spans, fuzzy-match to root text |
| Clean plain-text definitions | HTML parsing | Strip HTML, extract meaning |
| DPD structured metadata | Embedded JSON | Parse `@{...}@` pattern |
| Book titles (Pali & English) | In HTML `<title>` tags | Parse from cstpali |

### ❌ Not in the Data (would need external sources)
| Data | Notes |
|------|-------|
| English translations | Not included in this APK |
| Sutta numbering (PTS, Burmese, Thai) | Partially in page references (`pinfo P`, `pinfo M`, `pinfo V`) |
| Cross-references between suttas | Not encoded |
| Audio | Referenced but files not in DB |

---

## 5. Recommended Extraction Steps

### Step 1: Build the skeleton (structure)
- Parse all filenames to create `collections`, `books`, `text_layers` tables
- Map the collection codes (11→Vinaya mūla, 21→Vinaya aṭṭhakathā, etc.)

### Step 2: Extract all text segments
- Copy all 522,747 rows from `fts_tipitaka.db`
- Parse each `path` into structured fields
- Link each segment to its `text_layer`

### Step 3: Merge dictionary tables
- For each dictionary DB, query all sharded tables and union into one
- Parse DPD JSON metadata
- Strip HTML for plain-text definitions (keep HTML too for rendering)

### Step 4: Build commentary references
- For each commentary segment, extract `<span class="bld">` text
- Match quoted text against root text segments (same book)
- Store with confidence scores

### Step 5: Extract HTML content
- Decompress all cstpali entries
- Parse `<title>` for book names
- Extract page number references (PTS, Myanmar, VRI)

---

## 6. Size Estimates

| Table | Estimated Rows | Estimated Size |
|-------|---------------|----------------|
| segments | ~522,000 | ~200MB |
| dictionary_entries | ~150,000 | ~100MB |
| inflections | ~100,000 | ~80MB |
| word_relations | ~500,000 | ~20MB |
| compound_splits | ~200,000 | ~15MB |
| commentary_references | ~50,000 | ~5MB |
| book_html | ~8,900 | ~500MB (decompressed) |

---

## 7. Questions for Discussion

1. **Do you need English translations?** The APK only has Pali text + dictionaries. English translations would need to come from an external source (e.g., SuttaCentral, Access to Insight).

2. **What's the target database?** PostgreSQL? SQLite? This affects the schema design (JSON support, full-text search approach, etc.)

3. **How important is paragraph-level commentary alignment?** This is the hardest part — the bold-text matching will get ~80% accuracy. Do you need it, or is book-level linking enough?

4. **Do you need the Myanmar dictionary?** Or just English (PTS + DPD)?

5. **Do you want the HTML rendering capability?** Keeping the HTML allows you to render the text as it appears in the original app. But if you only need the data, plain text is simpler.

6. **What's the new app?** Understanding the use case will help decide what to prioritize.
