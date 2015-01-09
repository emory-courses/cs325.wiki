## Smoothing

* Create a package

01234567890123456789012345678901234567890123456789012345678901234567890

## Unigram

* Create a package [`ngrams`](../../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams).
* Create a class [`Unigram`](../../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/Unigram.java) under `ngrams`.
* Create a method `add`.
 * Increments the `count` of the `word`.
 * `@param word` the word to be added.
 * `@param count` the count to be incremented.
* Create a method `getLikelihood`.
 * `@return` the likelihood of the `word`.
 * `@param word` the word to retrieve the likelihood for.
* Create a method `resetLikelihoods`.
 * Resets all likelihoods from the count map and the total count.
* Create a method `getMaximumLikelihood`.
 * `@return` the (word, likelihood) pair whose likelihood is the highest.