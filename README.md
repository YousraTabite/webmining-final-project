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