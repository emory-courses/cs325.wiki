## Abstract Tagger

* Create a package [`cs325.tagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger).
* Download the [`TagList`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/TagList.java) class.
* Create an abstract class [`AbstractTagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/AbstractTagger.java).
* Create a constructor.
 * `@param classifier` a multi-classifier.
* Define a method `addSentence`.
 * Adds training instances from a sentences.
 * `@param words` the words in the sentence.
 * `@param tags` the pos-tags in the sentence.
* Define a method `train`.
 * Calls the `train` method in the `classifier`.
* Define a protected method `getFeatures`.
 * `@return` a list of string features from the current state.
 * `@param words` the list of words.
 * `@param tags` the list of previously found pos-tags.
 * `@param index` the current index.
* Declare an abstract method `decode`.
 * `@return` the list of tags with the overall probability.
 * `@param words` the list of words.

## Greedy, Exhaustive, Top, Beam Tagger

* Create classes [`GreedyTagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/GreedyTagger.java), [`ExhaustiveTagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/ExhaustiveTagger.java), [`TopTagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/TopTagger.java), and [`BeamTagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/BeamTagger.java).
* Override the `decode` methods using greedy, exhaustive, top, and beam decoding strategies.
* Reference: [`DSUtils`](../tree/master/src/main/java/edu/emory/mathcs/cs325/utils/DSUtils.java).

## Unit Test

* Test your decoding strategies using [`TaggerTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/tagger/TaggerTest.java).

## Quiz

* Complete the [`TopKTagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/TopKTagger.java) class such that it considers the top-_k_ highest probable predictions at each state.  Run your `TopKTagger` using [`TaggerTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/tagger/TaggerTest.java), where `k = 3`.  Submit your code and the results from `TaggerTest`.