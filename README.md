 Sentiment Analysis — CodeAlpha Internship Task 

## Project Overview
This project performs *Sentiment Analysis* using Python on a small sample of Amazon product reviews.  
The goal is to classify customer feedback as *Positive, **Negative, or **Neutral* based on the sentiment of the text using TextBlob.

##  Dataset
- A manually created dataset of 10 Amazon-style review sentences
- Column used: reviewText
- The dataset was generated directly inside the notebook using Python (no CSV required)

##  Tools & Libraries Used
- Python
- Pandas
- TextBlob
- Matplotlib

## Key Steps Performed
1. Created a small in-notebook dataset of reviews
2. Applied *TextBlob* to compute sentiment polarity
3. Classified each review:
   - Positive (polarity > 0)
   - Negative (polarity < 0)
   - Neutral (polarity = 0)
4. Visualized sentiment distribution using a *bar chart*

## Sample Output
Example review:
> “This product is amazing! I love it.” → *Positive*

The bar chart shows how many reviews fall into each sentiment category.


pip install pandas textblob matplotlib
python -m textblob.download_corpora
jupyter notebook
