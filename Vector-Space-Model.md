## Document
* Create a package [`document`](../tree/master/src/main/java/edu/emory/mathcs/cs325/document).
* Download [`clearnlp-lib.zip`](http://www.mathcs.emory.edu/~choi/courses/cs325/dat/clearnlp-lib.zip) and add all the jar files to your Java classpath.
* Download the [`Term`](https://github.com/emory-courses/cs325/blob/master/src/main/java/edu/emory/mathcs/cs325/document/Term.java) class and put it under `document`.

## Bag of Words Model

* Create a class [`VectorSpaceModel`](https://github.com/emory-courses/cs325/blob/master/src/main/java/edu/emory/mathcs/cs325/document/VectorSpaceModel.java).
* Define a method `toBagOfWords`.
 * `@param document`: a list of strings.
 * `@param df`: boolean.
 * Create a map whose keys and values are terms and their frequencies.
 * Populate the map using `document`.
 * Create an array of `Term` whose size equals to the size of the map.
 * For each term in the map:
   * If the term doesn't exist in `term_index_map`:
     * Increment `id_count`.
      * Put the term and its ID (`id_count`) to `term_index_map`.
      * Add the term to `term_list` and set its document frequency to `0`.
   * Add a `Term` to the array with its ID and term frequency.
   * If `df` is true, increment the document frequency of the term in `term_list`.
 * Sort and return the array.

## Euclidean distance

* Define a static method `getEuclideanDistance` under `VectorSpaceModel`.
 * `@param d1` an array of terms.
 * `@param d2` an array of terms.
 * `@return` the Euclidean distance between `d1` and `d2`.

## Cosine similarity

* Define a static method `getCosineSimilarity` under `VectorSpaceModel`.
 * `@param d1` an array of terms.
 * `@param d2` an array of terms.
 * `@return` the cosine similarity between `d1` and `d2`.

## Stop-word Generator

* Download [`train-docs.zip`](http://www.mathcs.emory.edu/~choi/courses/cs325/dat/train-docs.zip).
* Download the [`StopWordsGenerator`](../tree/master/src/main/java/edu/emory/mathcs/cs325/document/StopWordsGenerator.java) class and put it under `document`.

## Quiz 7

* Modify the [`toBagOfWords`] method so it returns both unigram and bigram terms.