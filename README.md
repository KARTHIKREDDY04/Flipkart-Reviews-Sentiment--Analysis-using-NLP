# Flipkart-Reviews-Sentiment--Analysis-using-NLP


This project focuses on performing sentiment analysis on Flipkart product reviews using Natural Language Processing (NLP) techniques. The goal is to classify customer opinions into positive or negative sentiment and provide insights that help users make better purchasing decisions.

Sentiment analysis (also called opinion mining) is an NLP task used to identify the emotional tone of textual data such as product reviews, feedback, and comments.

🎯 Objectives

Scrape product reviews from the Flipkart website.

Preprocess and clean raw textual data.

Perform sentiment classification on customer reviews.

Analyze sentiment distribution and insights for decision-making.

⚙️ Tech Stack

Programming Language: Python

Libraries & Tools:

BeautifulSoup – Web scraping

Requests – HTTP requests

NLTK – Text preprocessing

MonkeyLearn API – Sentiment classification

Jupyter Notebook – Implementation environment

🔄 Workflow
1️⃣ Data Collection (Web Scraping)

Product reviews are scraped directly from Flipkart pages using Python libraries like Requests and BeautifulSoup by parsing HTML content.

2️⃣ Data Preprocessing

To improve feature quality, the following preprocessing steps are applied:

Lowercasing

Removing punctuation

Stopword removal

Frequent/rare word filtering

Spelling correction

Tokenization

Stemming & Lemmatization

3️⃣ Sentiment Analysis

The cleaned reviews are analyzed using the MonkeyLearn API to classify sentiment polarity and confidence scores for each review.

📊 Results

The project demonstrates sentiment analysis on scraped reviews of a Dell Vostro 3478 laptop from Flipkart. Results show that nearly 90% of customers gave positive reviews, indicating overall satisfaction with the product.

✅ Conclusion

This project shows how NLP-based sentiment analysis can transform unstructured customer feedback into actionable insights. Businesses can use such analysis to improve product design, while customers can use it for informed decision-making.

🚀 Future Scope

Build a web application for real-time sentiment prediction

Train models without external APIs using structured datasets

Extend analysis to audio/text multimodal sentiment tasks
