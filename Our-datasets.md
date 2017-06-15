# Chinese news and stock indexes

You can download data from [Ray's GitHub](https://github.com/raynardj/aimeetup)

Have a look at jupyter notebook with explanations about dataset and CSV files with actual data


### Files:

* ind_hs300.csv - China Shanghai Shenzhen 300 Stock Index Futures

* ind_sh.csv - Shanghai Stock Index

* ind_sz.csv - Shenzhen Stock Index

* news_title.csv - news article titles with source and publication date

* news_content.csv - full article text for news from news_title.csv 


### Data preprocessing - todo:

* get more data, to have enough training, test and validation there should be not less than 50.000 merged news and related stock fluctuation records (rough estimate)

* both news_title.csv and news_content.csv have to be tokenized, probably using Stanford Word Segmenter

* merge financial data with news data


### Project goal

Try to merge the news data with stock data and predict stock changes.

We are aware that this is toy model that won't make us rich but the purpose of this exercise is to practice NLP with articles in Chinese language.

First step would be to train and predict basing only on article titles, in second step use whole article.


### Embeddings

Separately from datasets, during the meetup we will give everyone chinese pre-trained embeddings that can be used together with news data.