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

## Language Model Abstract Class

* Create a package [`ngrams/model`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/model).
* Create an interface [`ILanguageModel`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/model/ILanguageModel.java) under `model`.
* Create a constructor.
 * `@param model` a language model.
* Create an abstract method `getLikelihood`.
 * `@return` the likelihood of the `word1` and `word2` sequence.
 * `@param word1` the first word.
 * `@param word2` the second word following `word1`.

## Backoff

* Create a class [`Backoff`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/model/Backoff.java) under `model`.
 * Implement `ILanguageModel`.
* Create a constructor.
 * Initialize the weight for unigram.
 * `@param unigram` the unigram with smoothing.
 * `@param bigram` the bigram with/without smoothing.
 * `@param alpha` the prior.
* Override the methods `getLikelihood`.
 * `@return` the bigram likelihood if exists; otherwise, the unigram likelihood multiplied by the unigram weight.

## Interpolation

* Create a class [`Interpolation`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/model/Interpolation.java) under `model`.
 * Implement `ILanguageModel`.
* Create a constructor.
 * Initialize the weight for unigram.
 * `@param unigram` the unigram with smoothing.
 * `@param bigram` the bigram with smoothing.
 * `@param unigramWeight` the unigram weight.
 * `@param bigramWeight` the bigram weight.
* Override the methods `getLikelihood`.
 * `@return` the weighted bigram likelihood + the weighted unigram likelihood.

## Evaluation

* Assess `LaplaceSmoothing` and `DiscountSmoothing` using:
 * [`SmoothingTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/ngrams/SmoothingTest.java).