## Unigram

* Create a package [`ngrams`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams).
* Create a class [`Unigram`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/Unigram.java) under `ngrams`.
* Create a method `add`.
 * Increments the `count` of the `word`.
 * `@param word` the word to be added.
 * `@param count` the count to be incremented.
* Create a method `estimateMaximumLikelihoods`.
 * Estimates the maximum likelihoods of all words.
* Create a method `getLikelihood`.
 * `@return` the likelihood of the `word`.
 * `@param word` the word to get the MLE for.
* Create a method `getBest`.
 * `@return` the (word, likelihood) pair whose likelihood is the highest if exists; otherwise, `null`.
* Create a method `toSortedList`.
 * `@return` the list of (word, likelihood) pairs sorted in descending order.
* Create a method `getTotalCount`.
 * `@return` the total count of all unigrams.
* Create a method `getCountMap`.
 * `@return` the map whose keys and values are the words and their counts.
* Create a method `setLikelihoodMap`.
 * Assigns the likelihood map to this unigram.
* References:
 * [`HashMap`](http://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html), [`Entry`](http://docs.oracle.com/javase/8/docs/api/java/util/Map.Entry.html), [`Stream`](http://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html), [`Collector`](http://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html), [`Collections`](http://docs.oracle.com/javase/8/docs/api/java/util/Collections.html), [`Lambda`](http://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html).

## Bigram

* Create a class [`Bigram`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/Bigram.java) under `ngrams`.
* Create a method `add`.
 * Increments the `count` of the `word1` and `word2` sequence.
 * `@param word1` the first word.
 * `@param word2` the second word following `word1`.
 * `@param count` the count to be added.
* Create a method `estimateMaximumLikelihoods`.
 * Estimates the maximum likelihoods of all bigrams.
* Create a method `getLikelihood`.
 * `@return` the likelihood of the `word1` and `word2` sequence.
 * `@param word1` the first word.
 * `@param word2` the second word following `word1`.
* Create a method `getBest`.
 * `@return` the (word, likelihood) pair whose likelihood is the highest among words following `word` if exists; otherwise, `null`.
 * `@param word` the first word.
* Create a method `toSortedList`.
 * `@return` the list of (word, likelihood) pairs sorted in descending order whose words follow `word`.
 * `@param word` the first word.
* Create a method `getUnigramMap`.
 * `@return` the map whose keys and values are words and their unigram maps.

## Unit Tests

* Assess `Unigram` and `Bigram` using:
 * [`NgramTest#testUnigram()`](../tree/master/src/test/java/edu/emory/mathcs/cs325/ngrams/NgramTest.java).
 * [`NgramTest#testBigram()`](../tree/master/src/test/java/edu/emory/mathcs/cs325/ngrams/NgramTest.java).
* References:
 * [`Assert`](http://junit.sourceforge.net/javadoc/org/junit/Assert.html), [`@Test`](http://junit.sourceforge.net/javadoc/org/junit/Test.html).

## Quiz

* Download the [unigram](http://mathcs.emory.edu/~choi/courses/cs325/dat/1grams.txt) and [bigram](http://mathcs.emory.edu/~choi/courses/cs325/dat/2grams.txt) data.
* Complete the following code to estimate _P_(`w[0]`, ..., `w[6]`).  
* Submit a short report explaining how you derive this estimation.
* References: [`IOUtils`](../tree/master/src/main/java/edu/emory/mathcs/cs325/utils/IOUtils.java).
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