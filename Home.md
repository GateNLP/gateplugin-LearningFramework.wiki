![GATE](https://gate.ac.uk/plugins/gau-0.1/images/logo-gate.png)

# GATE Learning Framework Plugin

[NOTE: the documentation is still work in progress!!]

The Learning Framework is GATE's most recent machine learning plugin. It's still under active development, and undergoing some flux still, but stable enough to use. It offers a wider variety of more up to date ML algorithms than earlier machine learning plugins, currently supporting various [Mallet]( http://mallet.cs.umass.edu/) classification algorithms, Mallet's CRF implementation and [LibSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/). In addition Weka classification and regression algorithm can be used by running Weka externally using the [weka-wrapper](https://github.com/GateNLP/weka-wrapper) tool (see [Using Weka](UsingWeka)) or the [SciKit-Learn](http://scikit-learn.org/stable/) learning algorithms can be used by running SciKit Learn externally using the [sklearn-wrapper](https://github.com/GateNLP/sklearn-wrapper) tool (see [Using SciKit Learn](UsingSklearn)) or
[Keras](https://keras.io/) can be used by running it externally using the 
[keras-wrapper](https://github.com/GateNLP/keras-wrapper) tool (see [Using Keras](UsingKeras)).

It offers broadly the same functionality as the Batch Learning PR, with some differences--in addition to providing a broader range of algorithms, it is likely to be faster to train and apply under most circumstances, export to sparse ARFF format is included, and the interface design is a little different, offering more settings in the form of runtime parameters, and supporting multiple trained models in a more user-friendly way.

The Learning Framework implements different task modes:
- Classification, which simply assigns a class to each instance annotation. For example, each sentence might be classified as having positive or negative sentiment, each word may get assigned a part-of-speech tag, or a document may be classified as being relevant to some topic or not. With classification, the parts of text are known in advance and assigned one out of several possible class labels.
- Sequence tagging, also called Chunking, which finds mentions, such as locations or persons, within the text, i.e. the relevant parts of text are not known in advanced but the task is to find them.
- Regression, which assigns a numerical target, and might be used to rank disambiguation candidates, for example. This is similar to classification in that the relevant parts of text (sentences, words, ...) are known in advance, but instead of a nominal class label, a numeric value is assigned to those parts.

These are provided in separate processing resources (PRs), with separate PRs for training and application and evaluation plugins for classification and regression. The plugin also includes an export PR, allowing GATE to be used to prepare feature files from textual data that can then be exported and used outside of GATE.

Get started [here](GettingStarted)!

### Feature Overview

* Supports classification, regression, sequence tagging
* Supports learning algorithms from: LibSVM, Mallet, Weka (using a wrapper software) and Scikit-Learn (using a wrapper software)
* Supports various ways of handling missing values
* Supports coding of nominal values as one-of-k or as "value number"
* Supports instance weights
* Supports per-instance classification cost vectors instead of the class label for classification for per-instance cost aware algorithms (however none working yet)
* Supports limiting attribute lists to only those annotations which are within another containing annotation 
* Supports using pre-calculated scores for one-of-k coded nominal values, e.g. pre-calculated TF*IDF scores for terms or ngrams (for n-grams with n>1 the final score is calculated as the product of the individual pre-calculcated gram scores)
* Supports multi-valued annotation features for one-of-k coded nominal attributes: for example if the annotation feature is a List<String>, a dimension / feature is created for each element in the list
* Supports multi-valied annotation features for numeric attributes: in this case the elements (which must be doubles or must be convertible to doubles) are "spliced" into the final feature vector (e.g. for making use of pre-calculated word embeddings).


### Processing Resources:
* [[LF_TrainClassification]] train a classification model
* [[LF_ApplyClassification]] apply a trained classification model
* [[LF_TrainRegression]] train a regression model
* [[LF_ApplyRegression]] apply a trained regression model
* [[LF_TrainChunking]] train a model for sequence tagging / chunking
* [[LF_ApplyChunking]] apply a trined model for sequence tagging / chunking
* [[LF_Export]] export a training set to an external file
* [[LF_EvaluateClassification]] estimate classification accuracy
* [[LF_EvaluateRegression]] estimate regression quality

### Other important documentation pages:
* [[UsingWeka]] all about how to use Weka with the LearningFramework plugin.
* [[UsingSklearn]] all about how to use SciKit Learn with the LearningFramework plugin.
* [[UsingCostCla]] all about how to use CostCla (https://github.com/albahnsen/CostSensitiveClassification) with the LearningFramework plugin
* [[UsingKeras]] all about how to use Keras (https://keras.io/, a Deep Learning framework built on top of 
[TensorFlow](https://www.tensorflow.org/) and [Theano](http://deeplearning.net/software/theano/) with the LearningFramework plugin
* [[FeatureSpecification]] all about the feature specification file and what it can contain
* [[FeatureConversion]] more details on how machine learning features are created from the original document annotations
* [[AlgorithmParameters]] some general notes about algorithm parameters. Most parameters are documented with the wiki page about the PR where they can be used
* [[VectorValues]] how to use pre-caluclated embeddings and other vector-valued features
* [[SavedFiles]] the files that get saved as a result of training or exporting
* [[ServerForApplication]] describes the interaction with a HTTP server for carrying out the application of trained models
* [[API]] how to use the LearningFramework classes from Java/Scala/Groovy code and examples of how to use it with the [GATE Java Plugin](https://github.com/johann-petrak/gateplugin-Java)
* [[FAQs]]
* [[ImplementationNotes]] Development notes and notes on how things are implemented in the LearningFramework
