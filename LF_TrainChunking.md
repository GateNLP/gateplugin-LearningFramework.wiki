# LF_TrainChunking Processing Resource

The chunking training PR allows you to train a learner suitable for finding chunks in text, such as entity names or verb phrases. The PR has no init time parameters. Here are the runtime parameters:

* algorithmParameters—parameters influencing the algorithm, documented either in the library's own documentation or on this wiki
* classAnnotationType—the gold standard takes the form of correct annotations of the spans to be found, and the type of these annotations is indicated here, for example "Person"
* dataDirectory—Where to save the model
* featureSpecURL—The xml file containing the feature specification
* inputASName—Input annotation set containing attributes/class
* instanceType—annotation type to use as instance, which for chunking problems is commonly "Token"
* scaleFeatures—use a feature scaling method for preparation?
* sequenceSpan—for sequence classifiers only--gives the span across which to learn a sequence; for example a sentence is a meaningful sequence of tokens. Use this in conjunction with for example the CRF algorithm
* trainingAlgorithm—which algorithm to use

Features used in chunking problems tend to be a rich array of information about the token in question, helping to answer the question, is this in a chunk or is it out? (More specifically, the Learning Framework implements chunking using the BIO approach--is this token a beginning, an inside or an outside?) The simple example below uses a variety of features from the token, but it is equally acceptable to use features from other co-located annotation types.

    <ML-CONFIG>
    
    <ATTRIBUTE>
    <TYPE>Token</TYPE>
    <FEATURE>category</FEATURE>
    <DATATYPE>nominal</DATATYPE>
    </ATTRIBUTE>
    
    <ATTRIBUTE>
    <TYPE>Token</TYPE>
    <FEATURE>kind</FEATURE>
    <DATATYPE>nominal</DATATYPE>
    </ATTRIBUTE>
    
    <ATTRIBUTE>
    <TYPE>Token</TYPE>
    <FEATURE>length</FEATURE>
    <DATATYPE>numeric</DATATYPE>
    </ATTRIBUTE>
    
    <ATTRIBUTE>
    <TYPE>Token</TYPE>
    <FEATURE>orth</FEATURE>
    <DATATYPE>nominal</DATATYPE>
    </ATTRIBUTE>
    
    <ATTRIBUTE>
    <TYPE>Token</TYPE>
    <FEATURE>string</FEATURE>
    <DATATYPE>nominal</DATATYPE>
    </ATTRIBUTE>
    
    </ML-CONFIG>