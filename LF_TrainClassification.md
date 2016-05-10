# LF_TrainClassification Processing Resource

The classification training PR allows you to train a classifier suitable for problems such as language identification, genre identification, choosing which type to assign to named entities already located in the text and so forth. The PR has no init time parameters. Here are the runtime parameters:

* algorithmJavaClass—advanced—allows user to specify an algorithm on the basis of its Java class name
* algorithmParameters—parameters influencing the algorithm, documented either in the library's own documentation or on this wiki
* dataDirectory—Where to save the model
* featureSpecURL—The xml file containing the feature specification
* inputASName—Input annotation set containing attributes/class
* instanceType—annotation type to use as instance
* scaleFeatures—use a feature scaling method for preparation?
* sequenceSpan—for sequence classifiers only--gives the span across which to learn a sequence; for example a sentence is a meaningful sequence of words. More relevant to chunking problems.
* targetFeature—which feature on the instance annotation indicates the class?
* trainingAlgorithm—which algorithm to use

Set your instance to the annotation type that you wish to classify, for example "Sentence". These annotations must already be present in the input annotation set. Features used in classification problems are commonly the words contained within it, as for example given in the simple feature specification below:

    <ML-CONFIG>
    
    <NGRAM>
    <NUMBER>1</NUMBER>
    <TYPE>Token</TYPE>
    <FEATURE>string</FEATURE>
    </NGRAM>
    
    </ML-CONFIG>
