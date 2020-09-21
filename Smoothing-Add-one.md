### ADD one estimation
> this is to deal with bigram zero probability  
> also called laplacesmoothing  
> pretend we saw each word on more time than we did  
> just add one to all the counts  

![](https://github.com/jangsoohoon/NLP/issues/1#issue-705657098)

### Add-1 estimation is a blunt instrument
* So add-1 isn't used for N-grams:
* * we'll see better methods
* but add-1 is used to smooth other NLP models
* * for text classification
* * in domains where the number of zeros isn't so huge.

