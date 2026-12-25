# AI-Driven News Automatic News Summarization and Political Bias Analysis

**Measuring Ideological Shift Across Transformer-Based Models (BART, T5, Pegasus)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An NLP research project investigating ideological shifts in transformer-generated political news summaries using BERT-based bias classification, abstractive summarization models, trigger sentence identification and bias correction strategies.

## Publication Status

**Accepted – ICDAM 2026**

**Research Paper:** *Automatic News Summarization and Political Bias Analysis: Measuring Ideological Shift Across Transformer-Based Models.*

## Overview

Automatic news summarization makes information easier to consume, but does it preserve the original political perspective of an article?

This research investigates whether transformer-based summarization models unintentionally alter the ideological orientation of political news.

The study evaluates three summarization architectures — BART, T5 and Pegasus — and introduces a correction pipeline to improve ideological preservation in generated summaries.

## Dataset

**PoliticalBias AllSides Txt Dataset**

- Total articles: 17,054
- Political categories: Left, Center and Right
- Training samples: 11,154
- Validation samples: 2,848
- Testing samples: 3,052
- Source labels: AllSides Media Bias Chart

The dataset was cleaned, deduplicated and divided using pseudo-source-stratified splitting.

## Methodology

### 1. Political Bias Classification

Fine-tuned `bucketresearch/politicalBiasBERT` to classify political news articles into three ideological categories.

The classifier predicts:
- Left
- Center
- Right

### 2. Transformer-Based News Summarization

Three pretrained transformer models were evaluated:

| Model | Architecture |
|---|---|
| BART | facebook/bart-large-cnn |
| T5 | t5-small |
| Pegasus | google/pegasus-cnn_dailymail |

Each model generated summaries for 1,000 randomly sampled test articles.

### 3. Ideological Shift Detection

The original articles and generated summaries were passed through the fine-tuned political bias classifier.

A shift was recorded whenever the predicted political orientation of a summary differed from its original article.

### 4. Trigger Sentence Identification

Identified 1,620 sentences associated with ideological reassignment.

Sentences were selected based on:
- Agreement with the summary's predicted ideology.
- Difference from the original article's ideology.
- Classifier confidence threshold of 0.35.

### 5. Bias Correction Strategies

Three correction strategies were implemented:

- **S1 – Sentence Injection:** Incorporating relevant trigger sentences into the summarization input.
- **S2 – Prefix Conditioning:** Guiding the summarization model through additional input instructions.
- **S3 – Hybrid Approach:** Combining sentence injection and prefix conditioning.

The strategies were evaluated for their ability to recover the original political orientation.

## Experimental Results

### Political Bias Classifier

| Metric | Result |
|---|---:|
| Accuracy | 79.9% |
| Macro F1-score | 0.790 |
| Weighted F1-score | 0.801 |

### Ideological Shift Across Summarization Models

| Model | Political Shift Rate |
|---|---:|
| BART | 65.5% |
| T5 | 61.6% |
| Pegasus | 61.0% |

BART exhibited the highest ideological shift rate among the evaluated models.

### Bias Correction Performance

| Metric | Result |
|---|---:|
| Original Ideological Preservation Rate | 34.5% |
| Corrected Ideological Preservation Rate | 93.8% |
| Correction Success Rate | 90.5% |
| Trigger Sentences Identified | 1,620 |

The combined correction pipeline improved the Ideological Preservation Rate by **59.3 percentage points**.

## Visual Results

### 1. Political Bias Distribution

![Political Bias Distribution](results/political_bias_distribution.png)

### 2. Ideological Shift Comparison

![Ideological Shift Comparison](results/ideological_shift_comparison.png)

### 3. Bias Correction Performance

![Bias Correction Performance](results/bias_correction_performance.png)

*Add the corresponding experimental visualizations from the notebook to the results/ directory.*

## Key Findings

- All three summarization models exhibited ideological shifts in more than 60% of evaluated summaries.
- Left-to-Right was the most frequent shift direction, accounting for 43.6% of identified trigger sentences.
- A total of 1,620 trigger sentences were identified.
- The correction pipeline successfully recovered the original orientation in 90.5% of attempted corrections.
- Ideological Preservation Rate increased from 34.5% to 93.8%.

## Limitations

- The political bias classifier achieved 79.9% accuracy, so classification errors can affect downstream measurements.
- Political orientation is inherently subjective and cannot always be represented by three categories.
- Correction experiments primarily focused on BART-shifted summaries.
- Correction effectiveness was evaluated using the same classifier that detected ideological shifts, creating potential circularity.
- Manual verification was limited to 50 samples.
- Human evaluation of summary readability, factual accuracy and informational completeness requires further investigation.
- The study focuses on English-language political news and does not establish generalization across political systems or languages.

## How to Run

### Requirements

- Python 3.x
- Jupyter Notebook / Google Colab
- GPU recommended for transformer inference

### Installation

Clone the repository:

```bash
git clone https://github.com/Savn-says/news-summary-bias-shift-analysis.git
cd news-summary-bias-shift-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Dataset

Obtain the PoliticalBias AllSides Txt dataset and configure its path in the notebook.

### Execution

1. Open the Jupyter notebook in Google Colab or Jupyter.
2. Install the required dependencies.
3. Configure the dataset path.
4. Run the notebook cells sequentially.
5. Review classification, summarization, ideological shift and correction results.

Pretrained models are accessed through Hugging Face Transformers.

## Repository Structure

```text
news-summary-bias-shift-analysis/
│
├── README.md
├── news-bias-analysis.ipynb
├── requirements.txt
├── .gitignore
│
└── results/
    ├── political_bias_distribution.png
    ├── ideological_shift_comparison.png
    └── bias_correction_performance.png
```

## Research Contribution

This research investigates ideological preservation as an important dimension of automated news summarization.

By combining transformer-based summarization, political bias classification, trigger sentence analysis and input-side correction strategies, the study provides an experimental framework for identifying and mitigating ideological shifts in automatically generated political news summaries.

**Research Areas:** Natural Language Processing · Transformer Models · Political Bias Detection · Text Summarization · Responsible AI

**Technologies:** Python · BERT · BART · T5 · Pegasus · Hugging Face Transformers
