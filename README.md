## 📱 WhatsApp Chat Analyzer

A Streamlit-based web app to analyze WhatsApp chat data using Python, Pandas, Plotly, and NLP techniques.

## ⭐ Overview

WhatsApp Chat Analyzer is a web application that extracts insights from exported WhatsApp chats and displays them through interactive visualizations. </br>
It helps users understand conversation patterns, top contributors, emoji usage, word frequency, sentiment, mental health indicators, and more.

## 🚀 Features

### 🔍 Core Analytics

- Message statistics: total messages, active hours, top users
- Time-based trends: daily, weekly, monthly message patterns
- Emoji analysis: emoji frequency, top used emojis
- URL extraction: count and list all shared links
- Word cloud generation
- Media messages detection

### 🧠 Advanced Modules

- Sentiment analysis (Positive/Neutral/Negative)
- Toxicity / Safety check (inappropriate words detection)
- Spam detection (simple ML/keyword-based)
- Mental health indicators (stress, negativity signals)
- Parental monitoring & child safety insights
- Privacy-safe name masking option

## 🛠 Tech Stack

- Python
- Streamlit
- Pandas
- Plotly
- Seaborn
- Regex
- NLTK / TextBlob

## 📦 Installation
1. Clone the Repository
```
git clone https://github.com/jyotish-1491/whatsapp-chat-analyzer.git
cd whatsapp-chat-analyzer
```

2. Install Dependencies
```
pip install -r requirements.txt
```

3. Run the App
```
streamlit run app.py
```

## 📂 How to Export WhatsApp Chat

Open WhatsApp → `Select chat`

Tap `⋮` > `More` > `Export Chat`

Choose Without Media

Save the `.txt` file

Upload it to the app

## 📊 Features Explained

1. Chat Parsing & Cleaning
    - Regex-based extraction of date, time, author, and message
    - Handles different WhatsApp formats (Android/iOS)

2. Message Frequency
    - Activity heatmaps
    - Most active days/times
    - User contribution charts

3. Emoji Analysis
    - Extracts emojis
    - Ranks most used emojis
    - Visual emoji distribution

4. Word Cloud
    - Removes stopwords
    - Generates conversation word cloud

5. Sentiment & Safety
    - Detects negativity / stress signals
    - Flags harmful or abusive words
    - Detects potential spam
