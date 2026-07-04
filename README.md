# 📊 Sentiment Analysis using Machine Learning

## Overview

This project focuses on **Sentiment Analysis**, a Natural Language Processing (NLP) task that identifies and classifies the sentiment expressed in customer reviews. The objective of this project is to analyze textual data and determine whether a review expresses a positive, negative, or neutral sentiment. The project uses machine learning techniques to preprocess text, train classification models, evaluate their performance, and visualize the results through various graphs and word clouds.

By comparing multiple machine learning algorithms, the project provides insights into which model performs best for sentiment classification. The generated visualizations help in understanding the distribution of sentiments, model accuracy, and commonly used words in positive, negative, and neutral reviews.

---

## Objectives

- Perform sentiment analysis on customer review datasets.
- Clean and preprocess textual data for machine learning.
- Compare the performance of different machine learning models.
- Evaluate models using accuracy and confusion matrices.
- Visualize sentiment distribution and model performance.
- Generate word clouds for positive, negative, and neutral reviews.

---

## Features

- Text preprocessing and cleaning
- Sentiment classification using Machine Learning
- Model comparison and performance evaluation
- Confusion matrix visualization
- Sentiment distribution analysis
- Rating distribution visualization
- Word cloud generation
- Export of final prediction results

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- NLTK
- WordCloud

---

## Project Structure

```
sentiment-analysis/
│
├── data/
│   ├── Musical_instruments_reviews.csv
│   ├── boat_reviews.csv
│   └── final_results.csv
│
├── outputs/
│   ├── confusion_matrices.png
│   ├── model_comparison.png
│   ├── neutral_accuracy.png
│   ├── rating_distribution.png
│   ├── sentiment_pie_chart.png
│   ├── unreliability_summary.png
│   ├── wordcloud_positive.png
│   ├── wordcloud_negative.png
│   └── wordcloud_neutral.png
│
└── sentiment_analysis.ipynb
```

---

## Project Workflow

1. Import and load the dataset.
2. Clean and preprocess the review text.
3. Convert text into numerical features.
4. Train multiple machine learning models.
5. Predict sentiments for customer reviews.
6. Compare model performance using evaluation metrics.
7. Visualize the results using graphs and word clouds.
8. Export the final predictions.

---

## Output

The project generates the following outputs:

- Confusion Matrix
- Model Comparison Chart
- Rating Distribution Graph
- Sentiment Pie Chart
- Positive Word Cloud
- Negative Word Cloud
- Neutral Word Cloud
- Final Prediction Results (CSV)

---

## How to Run the Project

### Clone the repository

```bash
git clone https://github.com/Ghanishka13/sentiment-analysis.git
```

### Navigate to the project folder

```bash
cd sentiment-analysis
```

### Install the required libraries

```bash
pip install pandas numpy matplotlib scikit-learn nltk wordcloud jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook sentiment_analysis.ipynb
```

Run all notebook cells to reproduce the results.

---

## Future Improvements

- Deploy the project using Streamlit or Flask.
- Integrate Deep Learning models such as LSTM or BERT.
- Enable real-time sentiment prediction.
- Support multilingual sentiment analysis.
- Improve model accuracy using hyperparameter tuning.

---

## Author

**Ghanishka Tambe**

GitHub: https://github.com/Ghanishka13

---

## Acknowledgement

This project was developed as part of my learning journey in **Machine Learning** and **Natural Language Processing (NLP)**. It demonstrates the complete workflow of building a sentiment analysis model, from data preprocessing and feature engineering to model evaluation and visualization.
