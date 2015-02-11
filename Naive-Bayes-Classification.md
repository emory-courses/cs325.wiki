## Abstract Classifier

* Create a package [`cs325.classifier`](../tree/master/src/main/java/edu/emory/mathcs/cs325/classifier).
* Download [`Prediction`](../tree/master/src/main/java/edu/emory/mathcs/cs325/classifier/Prediction.java) and [`StringFeature`](../tree/master/src/main/java/edu/emory/mathcs/cs325/classifier/StringFeature.java) classes.
* Create an abstract class [`AbstractClassifier`](../tree/master/src/main/java/edu/emory/mathcs/cs325/classifier/AbstractClassifier.java).
* Define an abstract method `addInstance`.
 * Adds a training instance to the classifier.
 * `@param label` the class label.
 * `@param features` the features.
* Define an abstract method `train`.
 * Trains this classifier.
* Define an abstract method `predict`.
 * `@return` the list of predictions given the features. 
 * `@param features` the features.

## Naive Bayes Classifier

* Create a class [`NaiveBayes`](../tree/master/src/main/java/edu/emory/mathcs/cs325/classifier/NaiveBayes.java).
* Create a constructor.
 * Initialize an unigram for the prior table.
 * Initialize a map of bigrams for the feature tables.
 * Score a value for the unseen probability.
 * `@param epsilon` the unseen probability.
* Override `addInstance` by populating the prior and feature tables.
* Override `train` by calling `estimateMaximumLikelihoods` to the prior and feature tables.
* Override `predict` by finding probabilities for all labels given the feature.

## Quiz

Given the following 3 sentences consisting of `word/tag` pairs, create the prior table and the feature tables for *w*<sub>i</sub> and *t*<sub>i-1</sub>.  According to this table, what is the most likely tag sequence for the sentence `John did not like playing with Tom`?  Explain your answers.

```
John/noun   is/aux    studying/verb  with/prep  Mary/noun
Mary/noun   does/aux  not/adv        like/verb  studying/noun
Susan/noun  is/verb   also/adv       like/prep  Mary/noun
```