# Common Crawl Web Page Deduplication

Finds exact and near-duplicate pages in raw web archive data. The pipeline streams a WARC file from Common Crawl, turns HTML into clean text, detects duplicates in two stages and picks one page to keep from each group.

**Stack:** Python · warcio · BeautifulSoup · spaCy · scikit-learn · datasketch (MinHash-LSH) · Hugging Face Transformers · NetworkX · Neo4j

## Results

From one WARC file of crawl `CC-MAIN-2025-33`:

| Step | Count |
|---|---:|
| HTML pages extracted | 5,000 |
| English pages analysed | 1,821 |
| Candidate pairs from MinHash-LSH | 1,846 |
| Pairs confirmed by TF-IDF cosine similarity | 1,845 |
| Near-duplicate groups | 24 groups, 144 pages |
| Exact-duplicate groups | 18 groups, 122 pages |

The largest group was 56 copies of the same "One moment, please..." loading page, which shows how much boilerplate a raw crawl contains.

## Pipeline

```mermaid
flowchart LR
    A[Common Crawl WARC] --> B[Stream and parse HTML]
    B --> C[Detect language]
    C --> D[Clean and lemmatise]
    D --> E[SHA-256 hashing]
    D --> F[MinHash-LSH]
    F --> G[TF-IDF cosine check]
    G --> H[Union-Find groups]
    E --> I[JSON and CSV report]
    H --> I
    I --> J[Similarity graphs]
```

1. **Stream:** reads WARC records over HTTP with automatic retries, without downloading the whole file of about 920 MB.
2. **Extract:** detects each page's character set and converts the HTML to clean Unicode text.
3. **Prepare:** keeps English pages using a language detection model, then lemmatises with spaCy.
4. **Exact duplicates:** compares SHA-256 hashes of the cleaned text.
5. **Near duplicates:** MinHash-LSH quickly finds likely pairs (Jaccard of at least 0.85). TF-IDF cosine similarity then confirms them (at least 0.92).
6. **Group:** Union-Find joins the pairs into groups and picks one canonical page for each.
7. **Report:** saves pairs, groups and canonical pages as JSON, and the cleaned data as CSV.
8. **Explore:** draws similarity graphs, labels pages by news category with zero-shot classification, and includes code to load the links into Neo4j.

## Why two stages?

Comparing every page with every other page would take about 1.7 million comparisons for this sample alone. MinHash-LSH cuts that to 1,846 likely pairs, so the more precise check only runs where it matters.

## Getting started

```bash
pip install pandas requests warcio beautifulsoup4 unidecode spacy scikit-learn datasketch transformers torch networkx matplotlib neo4j
python -m spacy download en_core_web_sm
```

Open `warc_analysis_(12).ipynb` and run the cells in order. The notebook gets its data directly from Common Crawl. The Neo4j step is optional and needs your own database connection.
