## Smoothing Interface

* Create a package [`ngrams/smoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing).


## Laplace Smoothing

* Create a package [`ngrams/smoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing).
* Create a class [`Unigram`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/Unigram.java) under `ngrams`.
* Create a method `add`.
 * Increments the `count` of the `word`.
 * `@param word` the word to be added.
 * `@param count` the count to be incremented.
* Create a method `getMLE`.
 * `@return` the MLE of the `word`.
 * `@param word` the word to get the MLE for.
* Create a method `resetMLEs`.
 * Resets all MLEs using the count map and the total count.
* Create a method `getBest`.
 * `@return` the (word, MLE) pair whose likelihood is the highest if exists; otherwise, `null`.
* Create a method `toSortedList`.
 * `@return` the list of (word, MLE) pairs sorted in descending order.
 * `@see` [`StringDoublePair`](../tree/master/src/main/java/edu/emory/mathcs/cs325/utils/StringDoublePair.java).
