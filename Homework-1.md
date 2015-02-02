## Word Segmentation

Hashtags found in social networks (e.g., Twitter, Instagram) do not allow white spaces such that all words are glued together, which make them hard to interpret.  Your task is to write a program that segments word tokens in hashtags with white spaces.  For instance, you program takes an input string (e.g., "#therealdeal") and generates a list of strings representing the most likely word sequence (e.g., ["the", "real", "deal"]).

## Task 1

* Create a class `LastnameSegment` (e.g., `ChoiSegment`) under [`segment`](../tree/master/src/main/java/edu/emory/mathcs/cs325/segment).
 * Extend [`AbstractSegment`](../tree/master/src/main/java/edu/emory/mathcs/cs325/segment/AbstractSegment.java).
* Use either [`Backoff`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/model/Backoff.java) or [`Interpolation`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/model/Interpolation.java) for the language model.  If you create your own language model different from the ones above, make sure it implements [`ILanguageModel`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/model/ILanguageModel.java).
* Estimate the _n_-gram likelihoods using the data in [Quiz 1](Maximum-Likelihood-Estimation#quiz).  Use either [`LaplaceSmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/LaplaceSmoothing.java) or [`DiscountSmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/DiscountSmoothing.java). If you create your own smoothing, make sure it implements [`ISmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/ISmoothing.java)
* Make sure you handle unseen words (e.g., proper names, numbers).
* Feel free to use the code in [`Segment`](../tree/master/src/main/java/edu/emory/mathcs/cs325/segment/Segment.java).

## Task 2

* Test your program using the following tags.
```
#2thingsthatdontmix
#10turnons
#90s
#100thingsaboutme
#alliwant
#annoyingbios
#aprilfoolsjokes
#areallygoodejob
#arelationshipisoverwhen
#artistseveryonelikesbutidont
```
* Tune your program so it produces correct answers if possible.  I'll test your program with much more tags after submission.

## Task 3

* Briefly explain what kind of improvement you made in your program compared to the one we discussed in the class.
*  Write a report that explains how your program handles (or don't handle) the above examples.
* Submit your report and all necessary Java files.

## Extra Credit

* Improve your program such that it handles long hangtags (e.g., the last example above) without taking so much time.  Explain your approach in your report.