# Quant Toolkit News Sentiment Signal Generator

News Sentiment Signal Generator

Overview

Project Design
Collect financial news headlines from NewsAPI
Clean text
Apply sentiment analysis using Python libraries, including VADER and finBERT
Sentiment will be classified in daily stock-level signals
Combine sentiment results with market price data
Perform a backtest of simple trading strategies
Visualize results

Question

Technologies Used
Python
pandas, numpy
nltk/VADER
matplotlib
scikit-learn

Project Structure

src/

[]/ News collection
nlp/ Sentiment analysis
[]/ Signal generation
backtest/ Strategy
visualization/ Plots and analysis

data/

raw/ Raw headlines
processed/ Sentiment scores
market/ Price data

How to Run

Install dependencies
pip install -r
Collect news data
Generate sentiment scores
python src/nlp/finbert_model.py
Run backtest
python src/

Results
