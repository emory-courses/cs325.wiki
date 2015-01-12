## Unigram

* Create a package [`ngrams`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams).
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
* References:
 * [`HashMap`](http://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html).

## Bigram

* Create a class [`Bigram`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/Bigram.java) under `ngrams`.
* Create a method `add`.
 * Increments the `count` of the `word1` and `word2` sequence.
 * `@param word1` the first word.
 * `@param word2` the second word following `word1`.
 * `@param count` the count to be added.
* Create a method `getMLE`.
 * `@return` the MLE of the `word1` and `word2` sequence.
 * `@param word1` the first word.
 * `@param word2` the second word following `word1`.
* Create a method `resetMLEs`.
 * Resets all likelihoods using the unigram map.
* Create a method `getBest`.
 * `@return` the (word, MLE) pair whose likelihood is the highest among words following `word` if exists; otherwise, `null`.
 * `@param word` the first word.
* Create a method `toSortedList`.
 * `@return` the list of (word, MLE) pairs sorted in descending order whose words follow `word`.
 * `@param word` the first word.

## Unit Tests

* Assess `Unigram` and `Bigram` using the following tests.
 * [`NgramTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/ngrams/NgramTest.java).
* References:
 * [`Assert`](http://junit.sourceforge.net/javadoc/org/junit/Assert.html), [`@Test`](http://junit.sourceforge.net/javadoc/org/junit/Test.html).

## Quiz

* Download the [unigram](http://mathcs.emory.edu/~choi/courses/cs325/dat/1grams.txt) and [bigram](http://mathcs.emory.edu/~choi/courses/cs325/dat/2grams.txt) data.
* Complete the following code to estimate _P_(`w[0]`, ..., `w[6]`).  
* Submit a short report explaining how you derive this estimation.
```
Unigram unigram = new Unigram();
Bigram bigram = new Bigram();

IOUtils.readUnigrams(unigram, new FileInputStream("1grams.txt"));
IOUtils.readBigrams (bigram , new FileInputStream("2grams.txt"));
		
String[] w = {"he","came","to","my","school","to","study"};
double p = 1;

// to be filled.	

System.out.println(p);
```