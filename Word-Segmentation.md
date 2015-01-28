## Segment Abstract Class

* Create a package [`segment`](../tree/master/src/main/java/edu/emory/mathcs/cs325/segment).
* Put the [`Sequence`](../tree/master/src/main/java/edu/emory/mathcs/cs325/segment/Sequence.java) class under `segment`.
* Create an abstract class [`AbstractSegment`](../tree/master/src/main/java/edu/emory/mathcs/cs325/segment/AbstractSegment.java) under `segment`.
* Create a constructor.
 * `@param model` a language model.
* Create an abstract method `segment`. 
 * `@return` the word sequence segmented from the string with the highest probability. 
 * `@param s` the string to segment.

## Segment

* Create a class [`Segment`](../tree/master/src/main/java/edu/emory/mathcs/cs325/segment/Segment.java) under `segment`.
 * Implement `AbstractSegment`.
* Create a constructor.
 * `@param model` a language model.
* Override the `segment` method.
 * You may want to create an auxiliary method called recursively.

## Evaluation

* Assess `Segment` using: [`SegmentTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/segment/SegmentTest.java).

## Quiz 2

* Run [`SegmentTest`](../tree/master/src/test/java/edu/emory/mathcs/cs325/segment/SegmentTest.java) using the `unigramWeight` of `0.5` instead.  What are the new sequences and their maximum likelihoods?  Explain why the results change.