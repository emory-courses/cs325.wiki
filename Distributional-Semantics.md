## Term-Document Matrix

* Create a package [`cs325.semantics`](../tree/master/src/main/java/edu/emory/mathcs/cs325/semantics).
* Download [`la4j`](http://search.maven.org/remotecontent?filepath=org/la4j/la4j/0.5.5/la4j-0.5.5.jar) and add it to your project.
* Download the [`LatentSemanticAnalysis`](../tree/master/src/main/java/edu/emory/mathcs/cs325/semantics/LatentSemanticAnalysis.java) and put it under `semantics`.
* Define a method `getTopSimilarTerms(String term, int k)` that returns the top-`k` most similar terms of the specific `term`.
 * Measure the cosine similarity between `term` and each term in `td_matrix`, and score them in `List<ObjectDoublePair<String>>`.
 * Sort the list in reverse order and return the top-`k` terms.

## Quiz

* Compare the results of the top similar terms using TF-IDF and bag-of-words.  Give at least five examples.
* Use this data: [`clustering`]*http://www.mathcs.emory.edu/%7Echoi/courses/cs325/dat/clustering.zip).