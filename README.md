# Verdict: Movie Review Sentiment Analysis

Binary sentiment on 50k IMDB reviews. Benchmark TF-IDF + linear models against a fine-tuned DistilBERT, then analyze where the transformer wins (negation, sarcasm, long-range context).

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Comparing a linear model with a transformer on the same task shows what the extra compute actually buys.

| | |
|---|---|
| **Input** | A movie review |
| **Output** | positive or negative sentiment with confidence |
| **Category** | NLP Classification |
| **Difficulty** | Intermediate |

## Planned work

1. **Classical baseline**
2. **Fine-tune**
3. **Error analysis**
4. **Serve**

The end product: a side-by-side web demo.

## Data

IMDB Large Movie Review dataset: 25,000 train and 25,000 test, balanced, strongly polar reviews.

- <https://ai.stanford.edu/~amaas/data/sentiment/>
- <https://huggingface.co/datasets/stanfordnlp/imdb>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd verdict-movie-review-sentiment-analysis
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, scikit-learn, transformers, datasets, Gradio

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
