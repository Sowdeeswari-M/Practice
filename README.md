# Practice Projects

Two small data science / AI projects built as practice.

## Project 1: Article Review Predictor

### Problem
Predict which help-center articles need review (outdated or unhelpful).

### Data
400 articles (synthetic data) with word count, views, time on page,
helpfulness %, and days since last update.

### Approach
1. Cleaned data: removed 10 duplicates, filled missing values with the median.
2. EDA: statistics, correlations and charts.
3. Model: Random Forest, 80/20 train-test split.

### Results
- Accuracy: 96% (baseline of always guessing "no review": about 67%)
- Most important features: helpful_pct and last_updated_days

## Project 2: Help-Center Q&A with an LLM (RAG)

### Problem
Answer a customer's question using only the help-center articles, and say so when no article is relevant.

### Approach
1. Called the Gemini API to summarise and tag an article, using a system instruction and a low temperature for consistent output.
2. Turned articles and questions into embeddings and ranked articles by cosine similarity.
3. Retrieved the best article, then asked the LLM to answer using only that article (RAG).
4. Added a similarity threshold, so unrelated questions get "no relevant article found" instead of a wrong answer.

### Notes
- The articles are small made-up examples, and the threshold was tuned by hand on a few test questions.
- The API key is stored in a local `.env` file and is not uploaded to GitHub.

## How to run
1. `pip install -r requirements.txt`
2. Project 1: open `article_1.ipynb` and run all cells.
3. Project 2: create a `.env` file containing `GEMINI_API_KEY=your_key`, then open `llm_basics.ipynb` and run all cells.