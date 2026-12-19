# ChatGPT Reviews Analysis

In this project, I analyzed user reviews of ChatGPT using Python in Google Colab. I wanted to see overall ratings, sentiment, common complaints in negative reviews, and how things changed over time.

## Dataset
- File: chatgpt_reviews.csv
- Total rows before cleaning: 196,727
- Rows after removing 6 blank reviews: 196,721
- Date range: 2023-07-25 to 2024-08-23

## Files in this Repo
- ChatGPT_Reviews_Analysis.ipynb - Notebook with data cleaning, charts, sentiment analysis, word counts, and summary
- README.md - Project notes

## What I Did
1. Loaded the CSV file and checked columns, data types, and missing values.
2. Dropped 6 rows where `Review` was empty and changed `Review Date` to datetime format.
3. Checked rating counts and percentages, then plotted a bar chart.
4. Grouped ratings into Positive (>=4), Neutral (3), and Negative (<=2) and plotted sentiment counts.
5. Filtered negative reviews (15,455 rows), removed basic stop words, and checked the top 15 words.
6. Grouped data by month (`YearMonth`) to check monthly review count, average rating, and sentiment trend.

## Key Findings
- Average rating: 4.50 / 5
- Ratings share: 5★ (76.4%), 4★ (11.6%), 1★ (6.1%), 3★ (4.1%), 2★ (1.7%)
- Sentiment: Positive 88.00%, Negative 7.86%, Neutral 4.15%
- Common words in negative reviews: `use` (1,106), `doesn` (952), `time` (933), `please` (874), `error` (870), `working` (864), `work` (852), `login` (781), `chat` (772), `answer` (707)

## Notes & Limitations
- Sentiment here is based only on star ratings, so a few negative-rated reviews still have words like "good" or "great app".
- For a full walkthrough, the charts and outputs are inside the notebook.

## Next Steps
- Focus on app errors, login issues, and answer quality.
- Later, I can also compare rating-based sentiment with text-based sentiment.
