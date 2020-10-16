## NLTK
> NLTK isNatural Language Toolkit library 
### NLTK corpora
A corpusis a largebody of text or linguisticdata and is very important in NLP research for application development and testing.

### Text processing
To split a document into a list of units.
```
import nltk
text = "Who would have thought that computer programs would be analyzing human sentiments"

from nltk.tokenize import word_tokenize
tokens = word_tokenize(text)
print(tokens)
```
>stop word
```
import nltk
stopwords = nltk.corpus.stopwords.words('english')
print(stopwords)
```

### lemmatization (원형복원)
```
import nltk
import nltk.stem import wordNetLemmatizer

text = "who would have thought that computer programs would be analyzing human sentiments"
tokens = word_tokenize(text)
limmatizer = wordNetLmmatizer()
tokens = [lemmatizer.lemmatize(word) for word in tokens]
print(tokens)
```
Actually, we can see that the performance of the lemmatization is not good.
lemmatization is highly dependent on the root word mapping and is highly susceptible to incorrect root words transformation.

### stemming
this is similar to lemmatization but instead of looking up root words in a pre-built dictionary. this defines some rules based on which words are reduced to their root form. for example, it has a rule that stats that any word with ing as a suffix will be reduced by removing the suffix.
```
form nltk.stem import PorterStemmer
form nltk,tokenized import word_tokenize

text= "who would have thought that computer programs would be analyzing human sentiments"

tokens = word_tokenize(text.lower())
ps = PorterStemmer()
tokens = [ps.stem(word) for word in tokens]
print(tokens)
```
this is far from perfect because some stemmed words are not even english.
Nevertheless these techniques are quit popular for text preprocessing and vectorization. And you can also create more sophisticated solution by building on these basic functions to create your own lemmatizer and stmmer.

### POS (Part of speech tagging)
identifies the part of speech (noun, verb, adverb, and so on) So we can deduce its contextual meaning.
```
from nltk.tokenize import word_tokenize
text = "Usain Bolt is the fastest runner in the world"
tokens = word_tokenize(text)
[nltk.pos_tag([word]) for word in tokens]
```

### Textblob
this is a popular library used for sentiment analysis, part of speech tagging, translation , and so on. it is built on top of other libraries, including NLTK.

### Sentiment analysis
download textblob and corpora
pip install -U textblob
python -m textblob.download_corpora

```
from textblob import TextBlob
TextBlob("I love pizza").sentiment

=> Sntiment(polarity=0.5, subjectivity=0.6)
```
> polarity score ranges from -1 to 1 with -1 being the most negative sentiment and 1 being most positive sentiment.

> subjectivity score ranges from 0 to 1 with 0 implying that the statement is factual.

### Machine translation
Textblob use google taranslator's API to provide a very simple interface for translating text.
```
from textblob import TextBlob
languages = ['fr', 'zh-CN', 'hi']
for language in languages :
   print(TextBlob("Who knew translation could be fun")).translate(to=language)
```

### Part of speech tagging
```
TextBlob("The global economy is expected to grow this year").tags
=> The => DT, global => JJ
```

## VADER (Valence Aware Dictionary and sEntiment Reasoner)
this is recently developed lexicon-based sentiment analysis tool whose accuracy is shown to be much greater than the existing lexicon-based sentiment analyzers.
[easy-to-read For Vader](http://comp.social.gatech.edu/papers/icwsm14.vader.hutto.pdf)
> install Vader
```
pip install vaderSentiment
```

