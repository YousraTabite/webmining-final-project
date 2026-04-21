# webmining-final-project
Project Title

News Headlines Data Mining Project

Overview

This project collects and analyzes news headlines from two sources, Hacker News and The Guardian. The goal is to explore differences in topics, word usage, headline style, and sentiment between the two sources.

Data Sources
Hacker News (https://news.ycombinator.com/ )
The Guardian (https://www.theguardian.com/ )


Data Collection


I used Python with requests and BeautifulSoup to scrape headlines, links, and timestamps from both sources. The data was collected over multiple days and stored in CSV and pickle files. Duplicate entries were removed using source, headline, and link.

Data Processing

The raw data was cleaned and prepared for analysis.
Steps included:

Removing duplicates
Converting timestamps into dates
Counting words and characters in headlines
Removing common stopwords
Extracting most frequent words
Grouping data by source and date

This made the data easier to analyze and visualize.

Analysis and Visualizations

I created multiple graphs to explore the data:

Top common words in headlines
Top words by source
Headlines over time
Average headline length by source
Proportion of headlines by source
Sentiment analysis of headlines


Key Findings
Hacker News focuses more on technology topics
The Guardian focuses more on politics and global events
The Guardian has longer and more descriptive headlines
Hacker News headlines are shorter and more direct
Most of the dataset comes from Hacker News
Sentiment across both sources is mostly neutral


Tools Used
Python
Pandas
Matplotlib
NLTK
BeautifulSoup


How to Run
Run Part 1 to collect data
Run Part 2 to process data
Run Part 3 to generate visualizations


Author
Yousra Tabite