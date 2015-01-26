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

## Laplace and Discount Smoothing

* Create classes [`LaplaceSmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/LaplaceSmoothing.java) and [`DiscountSmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/DiscountSmoothing.java) under `smoothing`.
 * Implement `ISmoothing`.
* Create a constructor.
 * Initialize the smoothing prior.
 * `@param alpha` the prior.
* Override the methods `estimateMaximumLikelihoods`.
 * Apply each smoothing for `unigram` and `bigram`.
 * Save the likelihood of unseen words.
* Override the method `getUnseenLikelihood`.
 * `@return` the likelihood of unseen words saved by `estimateMaximumLikelihoods`.
* Override the method `createInstance`.

## Evaluation

* Assess `LaplaceSmoothing` and `DiscountSmoothing` using:
 * [`SmoothingTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/ngrams/SmoothingTest.java).
