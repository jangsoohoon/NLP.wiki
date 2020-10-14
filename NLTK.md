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

