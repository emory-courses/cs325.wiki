## Part-of-speech Tagging

Part-of-speech tagging is a task of finding grammatical categories of word tokens given a sentence.  Your task is to write a program that takes a sequence of word tokens (e.g., ["John", "bought", "a", "book"]) and generates a tag list (e.g., ["NNP", "VBD", "DT", "NN"]), where each tag represents the POS tag of each word token, respectively.  See [this page](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) for more details about different kinds of POS tags.

## Task 1

* Extend the [`AbstractTagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/AbstractTagger.java) class and write your own POS tagger.
* Feel free to take any approach we have discussed (e.g., GreedyTagger, ExhaustiveTagger, HMMTagger).
* Feel free to use any classifier we discussed (e.g., Naive Bayes, Hidden Markov Model).
* Explore more features for the best result.  Your grade will be based on how much improvement you make over the baseline [`HMMTagger`](../tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/HMMTagger.java).

## Task 2

* Download the following files.
 * Training: [`trn.pos`](http://mathcs.emory.edu/%7Echoi/courses/cs325/dat/trn.pos).
 * Development: [`dev.pos`](http://mathcs.emory.edu/%7Echoi/courses/cs325/dat/dev.pos).
* Use the training data for training your model.
 * See [`HW2Test`](../tree/master/src/test/java/edu/emory/mathcs/cs325/tagger/HW2Test.java).
* Use the development data for evaluating your approach.

## Task 3

* Write a report that explains what kind of improvement you made in your program compared to the one we discussed in the class.
* Submit your report and all necessary Java files.