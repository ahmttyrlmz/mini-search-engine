# Mini Search Engine

A dependency-free educational search engine using an inverted index, BM25 and log-scaled TF-IDF. The interface displays individual term contributions to each ranking score.

**[Live demo](https://ahmttyrlmz.github.io/labs/search/)** · Search for `huffman` and switch between BM25 and TF-IDF to compare the ranking scores.

## Run

```sh
python -m http.server 8000
```
Open http://localhost:8000. Add documents and switch ranking methods. The sample dataset is original educational text.

## Test

`node --test engine.test.js` (Node.js 22).

## Design

See [architecture](docs/architecture.md). Static hosting is sufficient; no remote indexing service or crawler is included. Documents added in the interface are temporary and reset on reload. Tokenization folds Turkish characters for convenient search but can conflate distinct words.

## License

MIT.