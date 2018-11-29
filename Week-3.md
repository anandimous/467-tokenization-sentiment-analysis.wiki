## Description:

This week I calculated the sentiment of all of Trump's tweets and displayed them in a graph. The three ratings are positive, negative, and neutral. The date range of the sentiment graph is tied to the range of the tweet graph. As demonstrated in the video, when you change the date range of the tweet graph, it automatically changes the range on the sentiment graph. The sentiment graph is not interactive at all. But now when you click on the tweet graph and select a specific tweet another text box will output the overall sentiment of that tweet. The sentiment is calculated and stored in the original CSV to save on computational time when in display mode. 

***
## State of our project:
A video showing the current state of our project [here](https://drive.google.com/file/d/1B5lW1MhpAyOry4DxL9Pkv_x0szfoAJRy/view?usp=sharing)
***

## WIP Updates

- [x] Create a CORPUS of Trumps tweets (e.g. Wordcount, sentiment analysis, possibly co-occurence), load from vector
  - [x] lowercase, strip: white space, special characters, stemming(?), numbers, punctuation
- [x] Create another text box that will output a WORD COUNT of words in that tweet of words used over the whole corpus
  - [x] renderTable(?)
- [x] Create SENTIMENT ANALYSIS graph:
  - [x] Tweet: overwhelming pos/neg
  - [x] Of whole corpus, possible line graph of positive/negative over TPD
- [ ] WordCloud (of corpus/tweet?)
- [ ] Connect words (in corpus/tweets) to donations
- [ ] Change in sentiment toward certian things
  - [ ] add search bar and plot results (e.g. - guns)