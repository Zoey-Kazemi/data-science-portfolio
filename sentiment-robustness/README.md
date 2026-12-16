
# Robustness Evaluation of Sentiment Classification Models

## Overview
This project evaluates the robustness of pretrained BERT and 
DistilBERT sentiment classification models against small changes 
in language, including negation, paraphrasing, and spelling errors.

## Dataset
A custom balanced challenge dataset of 120 labeled sentences 
organized into 30 groups, each containing:
- Original sentence
- Negated sentence
- Paraphrased sentence
- Sentence containing a spelling error

## Methodology
- Classification accuracy
- Matched-pair evaluation
- Confidence score analysis
- Comparative error analysis

## Results

| Condition | BERT | DistilBERT |
|---|---:|---:|
| Original | 96.7% | 93.3% |
| Negation | 96.7% | 96.7% |
| Paraphrase | 100% | 100% |
| Spelling errors | 90.0% | 83.3% |
| Overall | 95.8% | 93.3% |

## Key Findings
- BERT demonstrated slightly better overall performance.
- Spelling errors posed the greatest challenge for both models.
- Consistent predictions were not always correct.
- High classification accuracy alone may not fully capture 
  model robustness.

## Project Files
- [Full Research Report (PDF)](sentiment_robustness.pdf)
- [Challenge Dataset (CSV)](challenge_dataset.csv)

## Technologies
Python, Hugging Face Transformers, BERT, DistilBERT, NLP


