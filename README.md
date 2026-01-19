# Text Analytics and NLP Pipeline: Classical Machine Learning, BERT, and Topic Modeling on User Reviews

## Overview

This project presents an **end-to-end Natural Language Processing (NLP) and Text Analytics case study** focused on the analysis of **user-generated reviews**. The pipeline integrates **classical machine learning techniques**, **transformer-based models (BERT)**, and **topic modeling** to explore, classify, and interpret textual data.

The objective is to demonstrate a complete NLP workflow, covering **text preprocessing, feature engineering, model training, evaluation, and comparative analysis**. The project was originally developed as part of an academic assessment and has been adapted for **professional portfolio presentation**, with emphasis on clarity, reproducibility, and methodological transparency.

---

## Objectives

- Perform structured preprocessing of raw textual data
- Apply classical machine learning models for text classification
- Implement transformer-based text classification using BERT
- Conduct topic modeling to identify latent themes in user reviews
- Compare model performance and methodological trade-offs across approaches
- Highlight practical challenges encountered in real-world text analytics tasks

---

## Dataset

The project uses a **user reviews text dataset** containing short to medium-length textual entries expressing opinions, experiences, or feedback. The dataset is representative of real-world, user-generated content and includes linguistic variability, noise, and informal language.

⚠️ **Note:**  
The dataset is **not included** in this repository due to licensing, redistribution, and ethical considerations.

### How to obtain the dataset

1. Obtain the reviews dataset used for the coursework or an equivalent publicly available reviews dataset.
2. Place the dataset locally using the following structure:

```text
data/raw/
└── reviews_dataset.csv
```

## Methodology
The NLP pipeline consists of the following stages:

### Text Preprocessing
Text cleaning and normalization
Tokenization and stopword removal
Vectorization using classical techniques (e.g. TF-IDF)
Preparation of inputs for transformer-based models

### Classification
Classical machine learning models trained on vectorized text representations
Transformer-based classification using BERT for contextual embeddings

### Topic Modeling
Identification of latent topics within the review corpus
Interpretation of discovered topics to support qualitative analysis
Model performance is evaluated using accuracy-based metrics and comparative analysis between classical and deep learning approaches. Detailed implementation and results are provided in report.md.

```text
text-analytics-nlp-reviews-ml-bert/
├── README.md
├── report.md
├── MODEL_CARD.md
├── requirements.txt
├── notebooks/
│   └── reviews_nlp_pipeline.ipynb
└── data/
    ├── README.md
    └── raw/
        └── .gitkeep
```

## Reproducibility
To reproduce the analysis:
1. Obtain and place the dataset in data/raw/
2. Install required dependencies:
```text
pip install -r requirements.txt
```
3. Run the notebook:
```text
notebooks/reviews_nlp_pipeline.ipynb
```

## Limitations
Model performance is influenced by dataset size and linguistic diversity
Informal language and noise in user-generated content introduce ambiguity
Topic modeling results are sensitive to preprocessing and hyperparameter choices
Models are exploratory and not optimised for production deployment

## Disclaimer
This project is intended for educational and portfolio purposes only.
It should not be used for automated decision-making in production or
high-stakes environments.

## Author
AI & Machine Learning Graduate – Portfolio Project
Andreea Ionescu