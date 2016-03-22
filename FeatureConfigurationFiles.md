The feature specification file is similar to the configuration file in the Batch Learning PR, except that it includes only specifications of what features (attributes) to use. All other configuration information is specified as a runtime parameter. Example feature specification files for the two task types are included in the [tutorial](Tutorial). The name of the file doesn't matter. In this section, we review each feature type and its usage.

Three feature types are specified; attributes, n-grams and attribute lists. Here is an example of an attribute specification, in which the string of token is used:

    <ATTRIBUTE>
    <TYPE>Token</TYPE>
    <FEATURE>string</FEATURE>
    <DATATYPE>nominal</DATATYPE>
    </ATTRIBUTE>

Attribute elements take features from annotations co-located with the instance, or typically, from the instance itself. Type and feature specify the annotation type and feature to use. Datatype specifies if the attribute is nominal or numeric. The string of token is clearly a nominal feature, whereas the length of token would be numeric. Note that nominal features expand the feature space much more than numeric ones, and string of token in particular is computationally expensive since it leads to a feature (dimension) being added for every unique string in the corpus. Category of token would be computationally cheaper.

In the case that more than one annotation of the specified type co-locates with the instance, the first is used. In the case that multiple co-located annotations begin at the same offset, it is unclear which would be selected.

N-gram features are common in tasks such as sentence classification. Here is an example, in which a trigram for category of token is used:

    <NGRAM>
    <NUMBER>3</NUMBER>
    <TYPE>Token</TYPE>
    <FEATURE>category</FEATURE>
    </NGRAM>

N-gram features create training attributes from features for all examples of the specified annotation type within the span of the instance. Number indicates the size of a sliding window across the attribute annotations within the instance. For a bag of words model you would simply specify "1", but larger n-grams can be used. Note that n-grams (n>1) lead to a larger number of features being generated than unigrams or attribute features, so using string of token with n>1 is something to be done with consideration.

Only the nominal datatype is supported for n-gram features, since numeric features in the context of an n-gram are not meaningful.

Here is an example attribute list, in which a range of orth features of Token annotations are used to generate five features:

    <ATTRIBUTELIST>
    <TYPE>Token</TYPE>
    <FEATURE>orth</FEATURE>
    <DATATYPE>nominal</DATATYPE>
    <FROM>-2</FROM>
    <TO>3</TO>
    </ATTRIBUTELIST>

Attribute list features create learning attributes from the specified feature for each annotation of the specified type in the range specified around the instance. For example, -5 to 5 creates a total of ten attributes (assuming they are available to be had). This feature type can also be used to create positional features; for example on the previous or subsequent annotation. (This way of specifying positional features differs from that in the Batch Learning PR.) This type of feature essentially allows aspects of sequence learning to be included in a non-sequence learner. You might include the string of the token in position 2, for example, and find that the learner detects people more easily because verbs often appear in that position that are unique to people, such as "said". Such features would not be terribly useful if you were using a sequence learner such as Mallet's CRF, but for other learners, this information might be useful. Nominal and numeric types are both supported.
