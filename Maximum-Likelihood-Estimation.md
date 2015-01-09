## Unigram

* Create a package [`ngrams`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams).
* Create a class [`Unigram`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/Unigram.java) under `ngrams`.
* Create a method `add`.
 * Increments the `count` of the `word`.
 * `@param word` the word to be added.
 * `@param count` the count to be incremented.
* Create a method `getLikelihood`.
 * `@return` the likelihood of the `word`.
 * `@param word` the word to get the likelihood for.
* Create a method `resetLikelihoods`.
 * Resets all likelihoods using the count map and the total count.
* Create a method `getMaximumLikelihood`.
 * `@return` `null` if empty; otherwise, the (word, likelihood) pair whose likelihood is the highest among the others.
 * `@see` [`StringDoublePair`](../tree/master/src/main/java/edu/emory/mathcs/cs325/utils/StringDoublePair.java).
* Create a method `toSortedList`.
 * `@return` the list of (word, likelihood) pairs sorted in descending order.
 * `@see` [`StringDoublePair`](../tree/master/src/main/java/edu/emory/mathcs/cs325/utils/StringDoublePair.java).

## Bigram

* Create a class [`Bigram`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/Bigram.java) under `ngrams`.
* Create a method `add`.
 * Increments the `count` of the `word1` and `word2` sequence.
 * `@param word1` the first word.
 * `@param word2` the second word following `word1`.
 * `@param count` the count to be added.
* Create a method `getLikelihood`.
 * `@return` the likelihood of the `word1` and `word2` sequence.
 * `@param word1` the first word.
 * `@param word2` the second word following `word1`.
* Create a method `resetLikelihoods`.
 * Resets all likelihoods using the unigram map.
* Create a method `getMaximumLikelihood`.
 * `@return` `null` if not exist; otherwise, the (word, likelihood) pair whose likelihood is the highest among words following `word`.
 * `@param word` the first word.
* Create a method `toSortedList`.
 * `@return` the list of (word, likelihood) pairs sorted in descending order whose words follow `word`.
 * `@param word` the first word.










## Smoothing

* Create a package

01234567890123456789012345678901234567890123456789012345678901234567890
