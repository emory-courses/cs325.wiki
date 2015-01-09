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
 * `@return` the (word, likelihood) pair whose likelihood is the highest if exists; otherwise, `null`.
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
 * `@return` the likelihood of the `word1` and `word2` sequence if exists; otherwise, `0`.
 * `@param word1` the first word.
 * `@param word2` the second word following `word1`.
* Create a method `resetLikelihoods`.
 * Resets all likelihoods using the unigram map.
* Create a method `getMaximumLikelihood`.
 * `@return` the (word, likelihood) pair whose likelihood is the highest among words following `word` if exists; otherwise, `null`.
 * `@param word` the first word.
* Create a method `toSortedList`.
 * `@return` the list of (word, likelihood) pairs sorted in descending order whose words follow `word`.
 * `@param word` the first word.

## Unit Tests

* Assess `Unigram` and `Bigram` using the following tests.
 * [`UnigramTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/ngrams/UnigramTest.java), [`BigramTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/ngrams/BigramTest.java).
 * See [`@Test`](http://junit.sourceforge.net/javadoc/org/junit/Test.html), [`Assert`](http://junit.sourceforge.net/javadoc/org/junit/Assert.html).

