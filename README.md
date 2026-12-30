# Common Crawl Web Page Deduplication

Finds exact and near-duplicate web pages in a Common Crawl WARC file and groups them, so each group keeps one canonical page.

## Pipeline

1. **Fetch**: read the crawl list from the Common Crawl index API and download the `warc.paths.gz` list for crawl `CC-MAIN-2025-33`.
2. **Check**: test which WARC URLs respond before streaming them.
3. **Stream and parse**: stream WARC records with `warcio`, keep HTML responses, and detect the charset.
4. **Clean**: HTML to clean, Unicode-safe text with BeautifulSoup, then lemmatization with spaCy.
5. **Features**: TF-IDF vectors as content fingerprints.
6. **Near-duplicate candidates**: MinHash-LSH, then rerank candidate pairs by TF-IDF cosine similarity.
7. **Grouping**: Union-Find over the near-duplicate pairs, with one canonical page per group.
8. **Exact duplicates**: SHA-256 hash of the cleaned text.
9. **Report**: JSON report of pairs, groups and canonical pages, plus a cleaned CSV.
10. **Graphs**: NetworkX similarity graphs, a zero-shot news-category classifier (`facebook/bart-large-mnli`) and duplicate links between categories, loaded into Neo4j.

## Tech

Python, pandas, requests, warcio, BeautifulSoup, spaCy, scikit-learn (TF-IDF, MiniBatchKMeans), MinHash-LSH (datasketch), NetworkX, Hugging Face Transformers, Neo4j.

## Files

- `warc_analysis_(12).ipynb`: the full notebook.
