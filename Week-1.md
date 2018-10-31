This week has been primarily focused on gathering and pre-processing data. I found a great archive of all of Trumps tweets [here](http://www.trumptwitterarchive.com/). I downloaded them to a csv to make pre-processing easier with these fields: text, created_at, retweet_count, favorite_count, is_retweet, id_str. We originally applied for a twitter API key but found that there is no way to bulk download all of a users past tweets so we abandoned that. 
 
Our game plan right now and what we are working on is:
* data pre-processing:
  * text pre-processing:
    * create corpus by:
      * stemming
      * remove punctuation
      * remove numbers
      * remove special characters
      * remove words of length < 3 and length > 20
      * strip white space and change to lower case
  * use corpus to create a word frequency matrix
  * run sentiment analysis on above corpus using [sentimentr] library
  * highlight sentiment of specific buzzwords and observing trends over time

I cannot understate how great the upfront time cost of this will be. We have to research the correct libraries, the appropriate commands, how best to implement them, running everything will take time, etc, all of which are unfamiliar to us. But, once the text is processed we wont have to do it again which will make the rest of the project a lot easier.
