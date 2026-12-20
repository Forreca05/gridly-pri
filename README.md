# Gridly — PRI 2026/27

**A search engine for the history of Formula One.**

Project for the Information Processing and Retrieval (PRI) course at the Faculty of Engineering of the
University of Porto (FEUP).

Race results tell you *what* happened; the text explains *why*. Gridly joins the structured records of
[Jolpica F1](https://github.com/jolpica/jolpica-f1) with the articles of
[English Wikipedia](https://en.wikipedia.org) into one searchable collection, so you can look for things
like *wet races with a surprising result* or *drivers who returned after a serious injury*.

![Gridly search page](report/imgs/webapp.png)

## Highlights

- **2,058 documents** covering 1950–2026: 1,116 races, 719 drivers, 147 teams and 76 circuits.
- **Reproducible data pipeline**, from the raw sources to the final collection.
- **Apache Solr index** with a custom schema, field weights and a filter by document type.
- **Retrieval approaches compared**: BM25, thesaurus-based query expansion, pseudo-relevance feedback,
  semantic search, hybrid search and cross-encoder re-ranking.
- **Evaluation** on 13 information needs and 763 judged documents, with significance tests.
- **Web application** to search with any of the setups and compare them side by side.

## Getting started

You need Python 3, `make`, Docker and `curl`. The collection is already in the repository, so there is no
need to run the whole pipeline.

```bash
# 1. Create the virtual environment and install the dependencies
make -C pipeline requirements

# 2. Optional: passage vectors for semantic, hybrid and re-ranked search (~10 min on a CPU)
make -C pipeline embed

# 3. Start Solr and index the collection
./solr/startup.sh

# 4. Start the web application
.venv/bin/python solr/webapp.py
```

Open <http://localhost:8000>. The Solr interface is at <http://localhost:8983>.

Without step 2, the lexical setups still work, including the final system. `startup.sh` replaces any
existing container named `meic_solr`; to restart one that is already indexed, use `docker start meic_solr`.

### Rebuilding the collection

```bash
cd pipeline && make
```

This downloads the sources again and runs every step. Jolpica and Wikipedia keep changing, so a new
collection may differ from the one evaluated here.

## How it works

![Data preparation pipeline](report/imgs/pipeline.png)

1. **Collect**: download the Jolpica database dump and the Wikipedia article linked to each record.
2. **Prepare**: clean the wikitext, map article sections to fixed fields, reject documents with fewer than
   100 words and link races, drivers, teams and circuits to each other.
3. **Index**: load the documents into Solr, with separate text analysis for narrative text and for names.
4. **Search**: the final system expands the query with a Formula One thesaurus and ranks with BM25, field
   weights, a bonus for nearby word pairs and a filter by type.

## Results

Main setup of each approach, averaged over the 13 information needs:

| Setup | MAP | P@10 | nDCG@10 |
|---|---:|---:|---:|
| Schemaless Solr | 0.122 | 0.38 | 0.38 |
| Baseline (single field) | 0.150 | 0.48 | 0.51 |
| Boosted (field weights and type filter) | 0.247 | 0.66 | 0.66 |
| Semantic | 0.133 | 0.45 | 0.44 |
| Hybrid | 0.193 | 0.60 | 0.60 |
| Pseudo-relevance feedback | 0.252 | 0.66 | 0.67 |
| Cross-encoder re-ranking | 0.255 | 0.67 | 0.69 |
| **Thesaurus (final system)** | **0.262** | **0.68** | **0.70** |

The thesaurus is the only setup significantly better than the boosted one, by a small margin (p = 0.049).
Re-ranking helps most in the driver needs, while needs that depend on a cause, such as a race decided by
strategy, remain hard for every setup.

Of the 763 judged documents, 280 were judged by hand and 483 were labeled by an LLM. The LLM agreed
moderately with our own judgements on a sample (Cohen's κ = 0.51), and only its doubtful labels were
reviewed. The [report](report-67-delivery3.pdf) has the full method, all variants and the limitations.

To reproduce the evaluation, with Solr running and the passage vectors indexed:

```bash
.venv/bin/python solr/search.py      # run every setup (~15 min on a CPU)
.venv/bin/python solr/evaluate.py    # metrics, significance tests and figures
```

## Repository structure

| Path | Contents |
|---|---|
| [`pipeline/`](pipeline/) | Data collection, preparation, analysis and embeddings |
| [`data/`](data/) | Final collection, intermediate files and statistics |
| [`solr/`](solr/) | Schema, retrieval setups, judgements, evaluation and web application |
| [`docs/`](docs/) | Information needs and notes on each approach |
| [`report/`](report/) | LaTeX source of the final report |

More detailed guides, in Portuguese: [data pipeline](pipeline/README.md), [Solr and evaluation](solr/README.md)
and [retrieval approaches](docs/exploracoes.md).

## Authors

Emilie Kernivinen, João Ferreira, João Marques and José Ferreira

## Data licenses

The collection is derived from Jolpica F1 (CC BY-NC-SA 4.0) and Wikipedia (CC BY-SA 4.0); reuse of the data
must follow those licenses. This is an academic project with no affiliation to Formula 1 or the FIA.
