## Smoothing Interface

* Create a package [`ngrams/smoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing).
* Create an interface [`ISmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/ISmoothing.java) under `smoothing`.
* Create an abstract method `getMLEMap`. 
 * `@return` the map whose keys and values are the words and their MLEs.
 * `@param countMap` a map whose keys and values are the words and their counts.
 * `@param totalCounts` the total count of all words.
* Create an abstract method `getUnseenMLE`. 
 * `@return` the MLE of unseen word.
* Create an abstract method `createInstance`.
 * `@return` a new smoothing instance.

01234567890123456789012345678901234567890123456789012345678901234567890

## Laplace Smoothing

* Create a class [`LaplaceSmoothing`](../tree/master/src/main/java/edu/emory/mathcs/cs325/ngrams/smoothing/LaplaceSmoothing.java) under `smoothing`.
* Create a constructor.
 * Initialize the prior of Laplace smoothing.
 * `@param` prior the prior.
* Override the method `getMLEMap`.
 * Apply [Laplace smoothing](http://en.wikipedia.org/wiki/Additive_smoothing) and save the MLE for unseen word.
* Override the method `getUnseenMLE`.
 * `@return` the MLE of unseen word measured by `getMLEMap`.
* Override the method `createInstance`.
