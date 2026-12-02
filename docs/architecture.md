# Architecture

The tokenizer folds accents and Turkish dotted/dotless I, then extracts Unicode letter and number sequences. An inverted index stores term frequencies per document. Query evaluation only visits postings for matching terms. BM25 uses k1=1.2 and b=0.75 with positive inverse document frequency; TF-IDF uses log term frequency and smoothed IDF. Results use deterministic document-id tie breaking.

## Complexity

Indexing is linear in total token count, excluding tokenization overhead. Query cost is proportional to the sum of matching posting lengths plus O(R log R) sorting of R matching documents. Memory is proportional to distinct term-document pairs plus document text.

## Limitations

No stemming, phrase search, persistent index, crawling, or semantic ranking. The implementation is intended for small collections; no throughput benchmark is claimed.