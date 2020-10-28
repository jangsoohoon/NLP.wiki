### Lexicons
can be defined as the vocabulary of a person , language, or branch of knowledge.
can be thought of as a dictionary of terms that are called lexemes.
For instance The terms used by medical practitioners can be thought of as a lexicon for their profession.

### phonemes, graphemes, and morphemes
phonemes - can be thought of as the speech sounds, made by the mouth or unit of sound, that can differentiate one word from another in a language.

graphemes - are groups of letters of size one or more that can represent these individual sounds or phonemes.
            The word spoon consists of five letters that actually represent four phonemes, identified by the graphemes s, p, 00, n

morpheme - is the smallest meaningful unit in a language. the word unbreakable is composed of three mophemes
           un break able

### tokenization
### Issus with tokenization
```
sentence = "China's capital is beijing"
sentence.split()
["china's", "capital", "is", "beijing"]
```
> Actually, china's we don't know how to deal with china's. china's indicate china is
> second example is "Let's travel to hong kong from Beijing" when we split this how do we deal with hong kong.
> third is abbreviation and the word like "umm" which is not part of English vocabulary but it has the meaning in speech.

## Different types of tokenizers
### Regular xpressions-basd tokenizers
The nltk package in Python provides a regular expressions-basedtokenizers functionality.
```
from nltk.tokenize import RegexpTokenizer
s= "A Rolex watch costs in the range of @3000.0 - $8000.0 in USA"
tokenizer = RegexpTokenizer('\w+|\$[\d\.]+|\S+')
tokenizer.tokenize(s)
```

### Treebank tokenizer
this also uses regular expressions to tokenized text according to the Penn Treebank
this does a great job of splitting contractions such as doesn't to does and n't
```
from nltk.tokenize import TreebankWordTokenizer
s = "I'm going to buy a Rolex watch that doesn't cost more than $30000.0"
tokenizer = TreebankWordTokenizer()
tokenizer.tokenize(s)

out> I'm ==> i 'm , doesn't => does n't, $30000.0 => $ 30000.0
```

### TweetTokenizer
this is good at being understandable for emoticons, hashtags, and abbreviated text 
```
from nltk.tokenize import TweetTokenizer
s = "@anankedia I'm going to buy a Rolexxxxxx watch!!! :-D #happiness #rolex <3"
tokenizer = TweetTokenizer()
tokenizer.tokenize(s)

out > @anankedia, I'm going, to, Rolexxxxxx, :-D , #happiness, #rolex, <3
```
in case of Rolexxxxxx has lot of x character witch is popular now a day. but we should bring it to nomal as close as possible.
if we use parameter as reduce_len the word can be tokenized as Rolexxx
tokenizer = TweetTokenizer(strip_handles = True, reduce_len=True)

and the Parameter strip_handles, when set to True, removes the handles mentioned in a post/tweet. As can be sen in preceding output, @amankedia is tripped, since it is a handle.

preseve_case is when to set false, converts everything to lower case in order to normalize the vocabulary.





 



