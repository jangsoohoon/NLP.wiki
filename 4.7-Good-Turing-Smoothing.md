### Add-1 (Laplace) Smoothing
> Probability lap= count(Wi-1Wi) + 1 / count (Wi-1) + V
### More general formulations : Add-k
> More generally we can have Add-K smoothing. Add K to numerator and KV to the denominator. Put m=KV.
> > Add-K smoothing = count(Wi-1Wi) + k/ count (Wi-1) + KV
> > Add-K smoothing = count(Wi-1Wi) + m(1/V)/ count (Wi-1) + m

* In unigram prior smoothing, we replace (1/V) with P(Wi). This includes Interpolation as we include Unigram result in Bigram calculation. (Read Interpolation below). This works well but still cannot we used for Language Modelling.
* Add one smoothing makes massive changes in actual data. Its used in text-classification where the number of zeros are not large.

### Notation : Nc = Frequency of frequency c
* Nc = the count of things we've seen c times
* ex > 
* *  sam i am I am Sam I do not eat
I = 3, sam = 2, am = 2 , do =1, not = 1, eat = 1 ==> N1 = 3, N2 = 2, N3 = 1

### Good-Truing smoothing intuition
* you are fishing (a scenario form josh Goodman), and caught:
* * 10 carp, 3 perch, 2 whitefish, 1 trout, 1 salmon, 1 eel = 18 fish
* how likely is it that next species is trout? 1/18
* how likely is it that next species is new? 
* * Let's use our estimate of things-we-saw-once to estimate the new things
* * 3/18
* Assuming so, how likely is it that next species is trout?
* * must be less than 1/18

### Good Turing calculations
![](https://user-images.githubusercontent.com/3907357/94085575-7789b980-fe43-11ea-8b0b-647aad788b59.png)





