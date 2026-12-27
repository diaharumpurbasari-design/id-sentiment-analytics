# Indonesian Sentiment Analysis & Text Mining Suite

A curated collection of **Indonesian Natural Language Processing (NLP) and Machine Learning** case studies covering Google Play Store app review analytics and social media (X/Twitter) UTBK sentiment modeling.

## Case Studies Included

### 1. `playstore-ml-sentiment/` — Play Store App Review Analytics
- **Scope**: End-to-end Play Store review crawling, Indonesian slang normalization (`Kamus_Slang.tsv`), context-aware sentiment labeling, relevance & demographic analysis, and supervised machine learning classification.
- **Notebook**: `playstore_sentiment_ml.ipynb` along with custom Indonesian TSV lexicons and train/test datasets.

### 2. `utbk-social-sentiment/` — UTBK Social Media Sentiment & Word2Vec
- **Scope**: Data collection (`crawl_utbk_tweets.py`), text preprocessing (cleaning, tokenization, stopword removal, stemming), **Word2Vec** vector feature extraction (`word2vec_features.csv`), and sentiment classification on Indonesian UTBK discussions.
- **Notebook**: `utbk_sentiment_word2vec.ipynb`.

### 3. `app-review-text-mining/` — Multi-Stage Text Mining Pipeline
- **Scope**: Comparative feature representation and text mining evaluation in `advanced_text_mining_pipeline.ipynb`.

## Tech Stack

- **Language**: Python 3
- **Libraries**: Pandas, NumPy, Scikit-Learn, Gensim (Word2Vec), Sastrawi, NLTK, Matplotlib / Seaborn
- **Environment**: Jupyter Notebook / Google Colab

---
Developed by **Dia Harum Purbasari**
