# Twitter Sentiment Analysis

Analyzes tweet sentiment for a chosen topic and charts positive and negative results.

**Status:** Research code | **Stack:** Python, tweepy, TextBlob

[What It Does](#what-it-does) · [Project Structure](#project-structure) · [How To Run](#how-to-run) · [Notes And Limits](#notes-and-limits)

## What It Does

This script searches tweets about a topic you choose and scores how positive or negative each tweet reads. It then reports the share of tweets in each sentiment band and draws a pie chart of the results.

* **Search**: You enter a keyword or hashtag and a tweet count, and the script fetches matching English tweets through the Twitter API
* **Cleaning**: URLs, mentions, hashtags, and special characters are stripped from each tweet before scoring
* **Scoring**: TextBlob polarity places each tweet in one of seven bands from strongly negative to strongly positive
* **Reporting**: Percentages per band, average polarity, and a pie chart summarize the run

## Project Structure

* **`main.py`**: The sentiment analysis script and entry point
* **`setup.py`**: Package metadata and dependency list
* **`README.md`**: This file

## How To Run

Create an app in your Twitter developer account to obtain API credentials, then install the dependencies.

```bash
pip install tweepy textblob matplotlib
```

Add your own credentials to the authentication section of `main.py` on your machine, then run the script and answer the prompts.

```bash
python main.py
```

## Notes And Limits

* **Credentials stay local**: Never commit real API keys or tokens to the repository, and rotate any credential that has been shared in code
* **API changes**: The script uses an older tweepy search interface, so current Twitter API access rules may require code updates before it runs
* **Simple scoring**: TextBlob polarity is a lexicon based estimate and can misread sarcasm, slang, and context

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
