## Description:

This week we calculated and displayed Trump's sentiment towards certain buzz words such as "guns", "immigrants", "democrats", etc. in hopes of tying certain scores to events that happened during that time frame or to campaign donations. We were hoping to get access to some articles from the news libraries through our libraries and correlate those to our app but we did not have the time or the money to get a large enough bulk download. The buzz word sentiment graph is not tied to the date range as the other graphs are, that also would have taken some more time that we did not have. We also added a small graph that displays the individual word count of the selected tweet in the original tweet heat-map. We stripped url's, special characters, numbers, and punctuation. We also only included words that we greater than length 3 and smaller than length 20. 

***
## State of our project:
A video showing the current state of our project [here](https://drive.google.com/file/d/1BgLFW6yVBrijDmhbc9h_gAv-4dMdnSzt/view?usp=sharing)
***

## WIP Updates

- [x] Create a CORPUS of Trumps tweets (e.g. Wordcount, sentiment analysis, possibly co-occurence), load from vector
  - [x] lowercase, strip: white space, special characters, stemming(?), numbers, punctuation
- [x] Create another text box that will output a WORD COUNT of words in that tweet of words used over the whole corpus
  - [x] renderTable(?)
- [x] Create SENTIMENT ANALYSIS graph:
  - [x] Tweet: overwhelming pos/neg
  - [x] Of whole corpus, possible line graph of positive/negative over TPD
- [x] Change in sentiment toward certain things
  - [Not Done] add search bar and plot results (e.g. - guns)