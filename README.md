# Emoji-Based Sentiment Analysis Using Machine Learning

## 1. Project Overview

This project implements selected machine learning approaches from the research paper:

**"Sentiment Analysis of Emoji Fused Reviews Using Machine Learning and BERT" (2025).**

The study investigates how emojis influence sentiment classification and evaluates different approaches to processing emoji-containing text.

This implementation focuses on traditional machine learning techniques, using three different emoji-processing variants and two feature extraction approaches, TF-IDF and Word2Vec.

## 2. Research Objectives

The main objectives are:

- Analyse the effect of emojis on sentiment classification.
- Implement different approaches to emoji processing.
- Apply text preprocessing techniques to Twitter data.
- Extract textual features using TF-IDF and Word2Vec.
- Train and evaluate traditional machine learning classifiers.
- Compare implementation results with the results reported in the research paper.

## 3. Dataset

The project uses the **Twitter US Airline Sentiment Dataset**, containing 14,640 tweets.

The dataset includes three sentiment categories:

- Negative
- Neutral
- Positive

The dataset is used to investigate the relationship between emoji processing and sentiment classification performance.

## 4. Emoji Processing Variants

Three experimental variants were developed:

**Variant I: Emoji Removal**

Emojis and emoticons are removed from the tweets before text preprocessing. No SMOTE data augmentation is applied.

**Variant II: Built-in Emoji Dictionary**

Emojis are converted into descriptive text using the built-in emoji dictionary. SMOTE is applied to the training features to address class imbalance.

**Variant III: Custom Emoji Dictionary**

A small custom emoji dictionary is used to convert selected emojis into descriptive text. SMOTE is applied to the training features.

Note: The custom dictionary is an approximation and does not reproduce the original EMOJIXT dictionary containing 250 emojis described in the research paper.

## 5. Text Preprocessing

The following preprocessing techniques were applied:

- Lowercase conversion.
- URL and mention removal.
- Tokenization.
- Stop-word removal.
- Lemmatization.
- Stemming.
- Removal of unnecessary punctuation and special characters.

## 6. Feature Extraction

Two feature extraction techniques were implemented.

**TF-IDF (Term Frequency-Inverse Document Frequency)**

TF-IDF converts text into numerical feature vectors based on the importance of words in the dataset.

**Word2Vec**

Word2Vec generates word embeddings with 300 dimensions. Document representations are obtained by averaging the word vectors of individual tweets.

## 7. Machine Learning Models

The following classifiers were selected:

| Classifier | TF-IDF | Word2Vec |
|---|---|---|
| Random Forest | Yes | Yes |
| Support Vector Machine (SVM) | Yes | Yes |
| Logistic Regression | Yes | Yes |
| Multinomial Naive Bayes | Yes | No |

Multinomial Naive Bayes was evaluated using TF-IDF features because it requires non-negative input features.

## 8. Data Balancing

The dataset was divided into training and testing sets using an 80:20 stratified split.

SMOTE was applied to the training features of Variants II and III. The test datasets were kept unchanged to avoid data leakage.

Variant I was evaluated without SMOTE, following the experimental design of the paper.

## 9. Model Evaluation

The implemented classifiers are evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-score

The implementation results are compared with the corresponding results reported in the selected research paper.

## 10. Implementation Limitations

This project represents a partial implementation of the selected research methodology.

The following components were not completed:

1. BERT model training and evaluation.
2. MLflow experiment tracking and trained-model logging.

Additionally, the original EMOJIXT dictionary was not available for this implementation. A small custom emoji dictionary was used as an approximation.

Consequently, the implementation does not constitute a complete reproduction of the original research paper.

## 11. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Gensim
- Imbalanced-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## 12. Repository Contents

- `Assignment_2.ipynb`: Main implementation notebook.
- `paper/`: Selected research paper.
- `results/`: Experimental results and paper comparison.
- `screenshots/`: Screenshots of implementation outputs.

## 13. Conclusion

This implementation investigates the effect of different emoji-processing strategies on traditional machine learning-based sentiment classification.

It explores the use of TF-IDF and Word2Vec representations with multiple classifiers and evaluates their performance using standard classification metrics.

The results provide an experimental comparison of emoji-processing approaches, while acknowledging the limitations arising from the components that were not implemented.
