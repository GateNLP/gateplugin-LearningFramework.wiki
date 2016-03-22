# Tutorial

## Classification

For a sentence classification task, your corpus is prepared using ANNIE, so tokens and sentences are available in the default annotation set. Each sentence (in the default annotation set) is amended to include a "class" feature of "true", "false" or "unknown". The following feature specification is provided, indicating that bigrams of strings of tokens are to be used, along with unigrams of categories of token.

    <ML-CONFIG>

    <NGRAM>
    <NUMBER>2</NUMBER>
    <TYPE>Token</TYPE>
    <FEATURE>string</FEATURE>
    </NGRAM>

    <NGRAM>
    <NUMBER>1</NUMBER>
    <TYPE>Token</TYPE>
    <FEATURE>category</FEATURE>
    </NGRAM>

    </ML-CONFIG>

Runtime parameters are set as follows (ones not listed aren't relevant):

* classFeature: class
* classType: Sentence
* featureSpecURL: (give the location to which you saved the feature spec file)
* inputASName: blank (default)
* instanceName: Sentence
* mode: CLASSIFICATION
* outputASName: (leave it as default)
* saveDirectory: (your choice, but you have to say something)
* trainingAlgo: your choice! Anything other than additive regression will work. CRF isn't appropriate to the task.

You proceed to train and apply your model by selecting the appropriate operations and running the application. For further performance improvements, consider using a gazetteer to annotate key words of particular relevance, then include those as features. Try some different parameters with your learner, if different parameters are available.

## Named Entity Recognition

For a named entity recognition task, your corpus is prepared using ANNIE, so tokens are available. You are trying to find locations in the text, so in the default annotation set you have human-annotated "Location" annotations. Your feature specification file is as follows, indicating that you want to use the string of token and a range of categories of token spanning from minus one to two tokens before and after the start of the current instance token (the current instance counts as position one, so this is a total of three).

    <ML-CONFIG>

    <ATTRIBUTE>
    <TYPE>Token</TYPE>
    <FEATURE>string</FEATURE>
    <DATATYPE>nominal</DATATYPE>
    </ATTRIBUTE>

    <ATTRIBUTELIST>
    <TYPE>Token</TYPE>
    <FEATURE>category</FEATURE>
    <DATATYPE>nominal</DATATYPE>
    <FROM>-1</FROM>
    <TO>2</TO>
    </ATTRIBUTELIST>

    </ML-CONFIG>

Runtime parameters are set as follows (ones not listed aren't relevant):

* classType: Location
* featureSpecURL: (give the location to which you saved the feature spec file)
* inputASName: blank (default)
* instanceName: Token
* mode: NAMED_ENTITY_RECOGNITION
* outputASName: (leave it as default)
* saveDirectory: (your choice, but you have to say something)
* sequenceSpan: Sentence (if using CRF, ignored otherwise)
* trainingAlgo: your choice! CRF is a nice one for this kind of task LibSVM is a good all-rounder.

You proceed to train and apply your model by selecting the appropriate operations and running the application. For further performance improvements, consider different learner parameters and more features.
