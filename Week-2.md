This week we focused on starting the visualization phase of our project using our pre-processed data to display the frequency of Trumps tweets in a time-series based heat map. In addition to this, we also added a frame to the module to display the unprocessed tweet corresponding to the date-time range that the click event on the heat map is detected at.

***
### Blog Highlight
**A video showing the** [current state of our project](https://drive.google.com/file/d/1ntkm0oUR-V9vhMRKAFHgc9-NdPWkUzyY/view?usp=sharing)
***

## WIP Updates

- [x] Create a CORPUS of Trumps tweets (e.g. Wordcount, sentiment analysis, possibly co-occurence), load from vector
  - [x] lowercase, strip: white space, special characters, stemming(?), numbers, punctuation
- [x] Create another text box that will output a WORD COUNT of words in that tweet of words used over the whole corpus
  - [x] renderTable(?)
- [ ] Create SENTIMENT ANALYSIS graph:
  - [ ] Tweet: overwhelming pos/neg
  - [ ] Of whole corpus, possible line graph of positive/negative over TPD
- [ ] WordCloud (of corpus/tweet?)
- [ ] Connect words (in corpus/tweets) to donations
- [ ] Change in sentiment toward certian things
  - [ ] add search bar and plot results (e.g. - guns)