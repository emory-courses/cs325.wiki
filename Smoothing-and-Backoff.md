## Smoothing Interface

* Create a package [`ngrams/smoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing).
* Create an interface [`ISmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/ISmoothing.java) under `smoothing`.
* Create an abstract method `estimateMaximumLikelihoods`. 
 * Estimates the maximum likelihoods of all words in `unigram`.
 * `@param unigram` the unigram consisting of words and their counts.
* Create another abstract method `estimateMaximumLikelihoods`. 
 * Estimates the maximum likelihoods of all words in `bigram`.
 * `@param bigram` the bigram consisting of words and their counts.
* Create an abstract method `getUnseenLikelihood`. 
 * `@return` the likelihood of unseen words.
* Create an abstract method `createInstance`.
 * `@return` a new smoothing instance.

## Laplace Smoothing

* Create a class [`LaplaceSmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/LaplaceSmoothing.java) under `smoothing`.
* Create a constructor.
 * Initialize the prior of Laplace smoothing.
 * `@param alpha` the prior.
* Override two methods `estimateMaximumLikelihoods`.
 * Apply [Laplace smoothing](http://en.wikipedia.org/wiki/Additive_smoothing) for `unigram` and `bigram`.
 * Save the likelihood of unseen words.
* Override the method `getUnseenLikelihood`.
 * `@return` the likelihood of unseen words saved by `estimateMaximumLikelihoods`.
* Override the method `createInstance`.

