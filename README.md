# webmining-final-project
Web mining final project using API data collection, processing, and visualization.



Kind of data
News headline text collected from online news websites. The data will include headline titles, source, and time collected.

Questions
What words appear most frequently in news headlines
How headlines differ between news sources
What topics appear most often in current news
How headline patterns change over time

URLs
https://news.ycombinator.com
https://www.theguardian.com/us



Part 1: Data Acquisition

Collected news headline data using web scraping from:

https://news.ycombinator.com
https://www.theguardian.com/us

The script collects:

headline text
source
link
timestamp

The data is stored in:

raw_news_data.csv
raw_news_data.pkl

The pipeline allows repeated runs and automatically combines new data while removing duplicates.


Part 2: Data Processing

In this part, I processed the raw news headline data to make it easier to analyze and visualize. I first loaded the collected dataset and ensured there were no duplicate entries based on source, headline, and link. Then, I cleaned the headline text by converting it to lowercase and removing punctuation. I also removed common stopwords using NLTK to focus on meaningful words for analysis.

Next, I created additional variables such as word count and character count to compare headline structure across sources. I extracted the collection date from the timestamp to allow time-based analysis. I then generated tokenized versions of the headlines and calculated word frequencies overall and by source.

These processing steps make the data more usable by transforming raw text into structured information that can be analyzed and visualized, allowing for clearer comparisons and pattern identification in the final presentation.