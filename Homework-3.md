# Named Entity Recognition

Named entity recognition is a task of finding named entities such as persons, locations, or organizations (see the [CoNLL'03](http://www.cnts.ua.ac.be/conll2003/ner/) page for more details about the task).  Your task is to write a program using Perceptron to perform named entity recognition.

* Download the following files.
 * [Training file](http://www.mathcs.emory.edu/~choi/courses/cs325/dat/trn.ner).
 * [Development file](http://www.mathcs.emory.edu/~choi/courses/cs325/dat/dev.ner).
* Use either [`OneVsAllPerceptron`](https://github.com/emory-courses/cs325/tree/master/src/main/java/edu/emory/mathcs/cs325/perceptron/OneVsAllPerceptron.java), [`SubgradientPerceptron`](https://github.com/emory-courses/cs325/tree/master/src/main/java/edu/emory/mathcs/cs325/perceptron/SubgradientPerceptron.java), or create your own Perceptron algorithm `LastnamePerceptron` extending [`AbstractMultiPerceptron`](https://github.com/emory-courses/cs325/tree/master/src/main/java/edu/emory/mathcs/cs325/perceptron/AbstractMultiPerceptron.java).
* Create a feature extractor `LastnameFeatureExtractor` extending [`AbstractFeatureExtractor`](https://github.com/emory-courses/cs325/tree/master/src/main/java/edu/emory/mathcs/cs325/feature/AbstractFeatureExtractor.java), similar to [`SimpleFeatureExtractor`](https://github.com/emory-courses/cs325/tree/master/src/main/java/edu/emory/mathcs/cs325/feature/SimpleFeatureExtractor.java).
* Create a named entity recognizer `LastnameNERecognizer` extending [`AbstractFeatureExtractor`](https://github.com/emory-courses/cs325/tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/AbstractNERecognizer.java), similar to [`SimpleFeatureExtractor`](https://github.com/emory-courses/cs325/tree/master/src/main/java/edu/emory/mathcs/cs325/tagger/SimpleNERecognizer.java).
* Submit all codes you created and a report explaining your logic of generating all minimum spanning trees.