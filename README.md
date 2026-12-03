# Customer Review Sentiment Analysis

A three-class NLP classification project that predicts whether a customer review is **Negative**, **Neutral**, or **Positive** from its title and review text.

## Project overview

This project uses customer review ratings to derive sentiment labels, combines review titles and bodies, performs text-quality checks and preprocessing, and compares TF-IDF-based classification pipelines. The notebook also builds and verifies a serialized inference pipeline and generates a Streamlit deployment package.

## Problem statement

Customer reviews contain useful feedback, but manually reading and categorizing large volumes of text is time-consuming. This project explores an automated approach for classifying review text into three sentiment categories.

## Dataset

- File: `data/dataset.xlsx`
- Rows: 1,440
- Columns: `title`, `rating`, `body`
- Sentiment labels are derived from ratings: 1–2 = Negative, 3 = Neutral, 4–5 = Positive.
- The dataset was supplied with the project. No external dataset source is asserted.

## Dataset visualization

![Rating distribution](assets/rating_distribution.png)

## Workflow

1. Inspect dataset structure, missing values and duplicates.
2. Explore rating and sentiment distributions.
3. Combine review title and body.
4. Analyze review length, common words and bigrams.
5. Check URLs, HTML, scraping artifacts, Devanagari text and emoji presence.
6. Clean text while preserving meaningful Unicode and negations.
7. Split data using stratification and establish a majority-class baseline.
8. Compare TF-IDF pipelines using stratified cross-validation.
9. Select by mean cross-validated Macro F1 and evaluate on a held-out test set.
10. Inspect the confusion matrix and misclassified reviews.
11. Save and reload the complete production pipeline.

## Models

The notebook compares:
- Logistic Regression
- Multinomial Naive Bayes
- Linear Support Vector Classifier

The model pipeline applies TF-IDF with unigram and bigram features before classification.

## Evaluation results

The notebook reports the following held-out test results for Logistic Regression:

| Metric | Result |
|---|---:|
| Accuracy | 0.760 |
| Macro precision | 0.64 |
| Macro recall | 0.64 |
| Macro F1 | 0.64 |
| Majority-class baseline accuracy | 0.507 |

Class-level F1 scores:

| Sentiment | F1 |
|---|---:|
| Negative | 0.80 |
| Neutral | 0.27 |
| Positive | 0.85 |

The Neutral class is the main area for improvement. The model was selected using cross-validation on the training set; the held-out test set was reserved for final evaluation.

## Repository structure

```text
customer-review-sentiment-analysis/
├── assets/
├── data/
│   └── dataset.xlsx
├── notebooks/
│   └── customer_review_sentiment_analysis.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Setup

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/<your-username>/customer-review-sentiment-analysis.git
cd customer-review-sentiment-analysis

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/customer_review_sentiment_analysis.ipynb` and run the cells from top to bottom. The notebook expects the supplied workbook at `data/dataset.xlsx`.

## Deployment

The notebook includes cells that generate a Streamlit deployment package containing the application, model artifact, metadata, dataset copy, README and deployment dependencies. Run those notebook cells after training, then follow the generated deployment README.

## Limitations and future work

- Neutral sentiment is less accurately classified than the other classes.
- The dataset is relatively small and class distribution is uneven.
- Future work could expand the labelled dataset, test additional text representations, and evaluate multilingual or emoji-aware features.

## Author

**Rakshith**  
Data Science & Machine Learning  
[GitHub](https://github.com/)

## Application Preview

### Sentiment Prediction
![Sentiment Prediction](assets/sentiment_prediction.png)

### Prediction Results
![Prediction Results](assets/prediction_result.png)
