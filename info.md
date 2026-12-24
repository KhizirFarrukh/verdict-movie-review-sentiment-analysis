# Movie Review Sentiment Analysis

**Project name:** Verdict
**Category:** NLP Classification
**Difficulty:** Intermediate

## Overview

Binary sentiment on 50k IMDB reviews. Benchmark TF-IDF + linear models against a fine-tuned DistilBERT, then analyze where the transformer wins (negation, sarcasm, long-range context).

## Motivation

Comparing a linear model with a transformer on the same task shows what the extra compute actually buys.

## Problem definition

- **Input:** A movie review
- **Output:** positive or negative sentiment with confidence

## Data

IMDB Large Movie Review dataset: 25,000 train and 25,000 test, balanced, strongly polar reviews.

- <https://ai.stanford.edu/~amaas/data/sentiment/>
- <https://huggingface.co/datasets/stanfordnlp/imdb>

## Approach

- **Classical baseline:** TF-IDF n-grams with logistic regression and linear SVM.
- **Fine-tune:** DistilBERT with truncation strategies for long reviews.
- **Error analysis:** Build slices for negation, sarcasm, mixed opinions and length.
- **Serve:** A small demo showing both models side by side.

**Models compared:** Lexicon rule, TF-IDF with logistic regression, linear SVM, DistilBERT.

## How success is measured

Accuracy and F1 overall and per slice, with latency and model size; target about 92% for the transformer.

## Challenges

- Truncation drops the verdict at the end of a review.
- Overstated gains.

## Deliverable

A side-by-side web demo.

## Technology

Python, scikit-learn, transformers, datasets, Gradio

## Possible extensions

- Test transfer to product reviews without retraining.
