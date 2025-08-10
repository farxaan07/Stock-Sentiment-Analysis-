# 📈 Stock Sentiment Analysis – News Meets Market Data  

This project combines **web scraping, sentiment analysis, and machine learning** to explore how news sentiment impacts stock price movements. Using **BeautifulSoup** for scraping and **yFinance** for stock data, the pipeline analyzes headlines from Yahoo Finance/Bloomberg, calculates sentiment scores, and predicts market trends.  

---

##  What This Project Does  
1. **Scrapes Headlines** – Collects 150+ financial news headlines for Tesla, NVIDIA, and Amazon over a 3-month period.  
2. **Merges with Market Data** – Fetches historical OHLC (Open, High, Low, Close) data using `yfinance`.  
3. **Performs Sentiment Analysis** – Uses **VADER** & **TextBlob** to score headlines for positivity, negativity, neutrality, and polarity.  
4. **Predicts Stock Trends** – Trains multiple ML models (Logistic Regression, SVM, Random Forest, DNN, etc.) to predict if the closing price will be higher than the opening price.  
5. **Visualizes Insights in Tableau** – Creates an interactive dashboard linking sentiment scores with price performance.  

---

##  Tech Stack  
- **Languages:** Python  
- **Libraries:** BeautifulSoup, yFinance, Pandas, NumPy, Matplotlib, Scikit-learn, TensorFlow, NLTK, TextBlob  
- **Visualization:** Tableau  
- **Models:** Logistic Regression, LDA, SVM, Random Forest, Deep Neural Network  

---
