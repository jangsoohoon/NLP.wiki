### Backoff and Interpolation
> Sometimes it helps to use less context
> > condition on less context for contexts you havan't learned much about

> Back off 
> > use trigram if you have good evidence, otherwise bigram, otherwise unigram
> > if trigram show only one time this is not enough So we should backoff to smaller one.

> Interpolation
> > mix unigram, bigram, trigram to get the benefits of all of them

### Two linear Interpolation
![Linear Interpolation](https://user-images.githubusercontent.com/3907357/93944384-9b7bcb00-fd6f-11ea-9ce8-b0c2760f53ad.png)

### how to set the lambdas
> use a held-out corpus
> >   training Data  |  Held-Out data  |  Test Data

> Choose lamba to maximize the probability of held-out data:
> > Fix the N-gram probabilities on the training data
> > then search for lamba that give largest probability to held-out set:
![set lambdas](https://user-images.githubusercontent.com/3907357/93945066-2f01cb80-fd71-11ea-8ae1-1bf4ee15560f.png)

### Unknown words : Open versus closed vocabulary tasks
> if we have Out of vocabulary (OOV) Then open vocabulary task and replace the OOV to <UNK>
> training of <UNK> probabilities
> > create a fixed lexicon L of size V (lexicon 어휘집)
> > At text normalization phase, any traning word not in L changed to <UNK>
> > now we train its probabilities like a normal word

> At decoding time
> > if text input : use UNK probabilities for any word not in training.

### Huge web-scale n-grams
> How to deal with, e.g., Google N-gram corpus

> Pruning
> > only store N-grams with count > threshold
> > > remove singletons of higher-order n-grams
> > Entropy-based pruning ?

> Efficiency
> > Efficient data structures like tries
> > Bloom filters : approximate language models
> > store words as indexes, not strings
> > > Use Huffman coding to fit large numbers of words into two bytes
> > Quantize probabilities (4-8bits instead of 8-byte float)

### Smoothing for Web-scale N-grams
> > "Stupid backoff" a simple backoff model that backs off to lower order n-gram models
if the higher order count is 0 and discounts the lower order n-gram model by a constant factor. The default discount is 0.4. Stupid Backoff is the default model.
![](https://user-images.githubusercontent.com/3907357/93947696-59568780-fd77-11ea-81e3-3d75111bbab6.png)

### N-gram Smoothing Summary
> Add-1 smoothing:
> > Ok for text categorization,not for language modeling

> The most commonly used method:
> > Extended Interpolated Kneser-Ney

> For very large N-grams like the Web:
> > Stupid backoff


