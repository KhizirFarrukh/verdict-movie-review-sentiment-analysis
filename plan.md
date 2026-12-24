# Plan: Verdict (Movie Review Sentiment Analysis)

## Objective

**Given:** A movie review.

**Produce:** positive or negative sentiment with confidence.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a side-by-side web demo.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: IMDB Large Movie Review dataset: 25,000 train and 25,000 test, balanced, strongly polar reviews.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Classical baseline

TF-IDF n-grams with logistic regression and linear SVM.

### Phase 2: Fine-tune

DistilBERT with truncation strategies for long reviews.

### Phase 3: Error analysis

Build slices for negation, sarcasm, mixed opinions and length.

### Phase 4: Serve

A small demo showing both models side by side.

### Phase 5: Package and write up

- Build the deliverable: a side-by-side web demo.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Lexicon rule, TF-IDF with logistic regression, linear SVM, DistilBERT.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Accuracy and F1 overall and per slice, with latency and model size; target about 92% for the transformer.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Truncation drops the verdict at the end of a review | Compare head, tail and head-plus-tail |
| Overstated gains | Use a paired significance test |

## Tools

Python, scikit-learn, transformers, datasets, Gradio

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Classical baseline
- [ ] Phase 2: Fine-tune
- [ ] Phase 3: Error analysis
- [ ] Phase 4: Serve
- [ ] Phase 5: Package and write up
