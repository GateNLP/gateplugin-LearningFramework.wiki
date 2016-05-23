# Feature Specification File

The feature specification file is a file that describes how machine learning features should get constructed from the GATE document. Machine learning features are different from the features in a GATE feature map. Roughly, the machine learning features are key/value pairs which are created in a certain way for each machine learning example that should get added to the training set during training time or should get classified during application time. These key/value pairs can be created from the original document text, from features from the feature map of the instance annotation, from features from the feature map of annotations that precede, follow or overlap with the instance annotation and various other ways. The feature specification file describes most of how this is done, while the instance annotation parameter in the PR describes which annotation is used to start with.

## XML representation of the Feature Specification File

The Feature Specification file is an XML file that should be encoded in UTF-8. It can have any root element, but something like `<LearningFramework>` is recommended for clarity.

Nested within the root element there must be 1 or more attribute specification elements. An attribute specification is one of the following possible elements and contains in turn nested elements that further describe each attribute specification. The case of the element names does not matter (e.g. `<ATTRIBUTE>` and `<attribute>` and `<aTTriButE>` all work equally)

### `<ATTRIBUTE>`

This describes a feature that is taken from the instance annotation or from an overlapping annotation of some specified type if the `<TYPE>` element is present. If the `<TYPE>` element is present and is identical to the instance annotation type specified as PR parameter, then the features are taken from the original instance annotation. If the `<TYPE>` element is present and different from the instance annotation type specified for the PR, then the first annotation of that type that overlaps with the instance annotation is used. If there are several such annotations that overlap, the longest is chosen, if there are several of those, a random one is selected. If there is no overlapping annotation, no feature is created for that instance.

Nested elements:
* `<FEATURE>` the name of the feature to use from source annotation. If this is missing then a boolean feature is created that indicates the presence of the source annotation. Otherwise a feature is created according to the specified datatype.
* `<DATATYPE>` one of `bool`, `numeric`, `nominal`. This must be specified if a `<FEATURE>` is specified. If `<FEATURE>` is absent, it must be `bool` or absent, in which case `bool` is assumed.
* `<TYPE>` the annotation type of the annotation to take the feature from. If this is missing then the instance annotation is used, whatever its type. If this type is identical to the instance annotation type, the instance annotation is used and everything is done as if the type were missing. If the type is specified and different from the instance annotation type, the longest annotation of that type that overlaps with the instance annotation is used.
* `<CODEAS>` one of `one_of_k` or `number`. This is only allowed for nominal features, if absent `one_of_k` is used. `one_of_k` represents every value for an attribute as a different numeric ML feature with a value > 0.0 if that value occurs and 0.0 if it does not occur in an instance. NOTE: currently, the value is always 1.0 if the value occurs in the instance.

### `<ATTRIBUTELIST>`


### NOTES

"Not creating a feature for an instance": machine learning features are created dynamically as they are encountered. For example, if an `<attribute>` specification specifies a type but the training set contains no annotation of that type that overlaps with any of the instance annotations, then the feature or features from that specification are never created and not in the training set. However if some instances contain an overlapping annotation and others do not, then a feature which is created for one instance is not created for a different instance. In that case, the feature is in the training set but will be treated as a "missing value" in which case what happens exactly depends on the missing value treatment specified for that attribute and on the learning algorithm (because some missing value treatments are not supported by some learning algorithms). The default is in most cases that a missing value is treated like the value zero (0.0). 

## Machine Learning Feature Names

The internal feature names used for machine learning are generated from the annotation type, feature map feature name, attribute specification type, the details specific to an attributelist or ngram attribute and possibly the actual value encoded in a one-of-k fashion. They follow the following scheme:

* The first part is the "attribute name" which is either the annotation type combined with the feature map feature name and separated by "┆" or the value of the `<NAME>` element of the attribute specification. If the feature is taken from the instance the annotation type is empty. If no feature map feature is specified, the feature name is empty. Examples are "Mention┆string", "┆category", "Token┆", or "myCoolFeature1".
* The "attribute name" is followed by the separator character "╬"
* This is followed by the attribute specification type: "A" for `<ATTRIBUTE>`, "L" for `<ATTRIBUTELIST>` or "N" for `<NGRAM>`
* For an attributelist, this is followed by the element number, an integer, if negative it includes the minus character
* For an ngram, this is followed by the "n" of ngram, e.g. "2" for 2-grams.
* If this feature represents the one-of-k coding of a nominal value, then this is followed by "═" (this is a different Unicode character than the normal equal sign!) followed by the value. If the value is an ngram with n>1, then the parts of the ngrams are separated by "┋"