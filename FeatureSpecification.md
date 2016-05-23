# Feature Specification File

The feature specification file is a file that describes how machine learning features should get constructed from the GATE document. Machine learning features are different from the features in a GATE feature map. Roughly, the machine learning features are key/value pairs which are created in a certain way for each machine learning example that should get added to the training set during training time or should get classified during application time. These key/value pairs can be created from the original document text, from features from the feature map of the instance annotation, from features from the feature map of annotations that precede, follow or overlap with the instance annotation and various other ways. The feature specification file describes most of how this is done, while the instance annotation parameter in the PR describes which annotation is used to start with.

## XML representation of the Feature Specification File

The Feature Specification file is an XML file that should be encoded in UTF-8. It can have any root element, but something like `<LearningFramework>` is recommended for clarity.

Nested within the root element there must be 1 or more attribute specification elements. An attribute specification is one of the following possible elements and contains in turn nested elements that further describe each attribute specification. The case of the element names does not matter (e.g. `<ATTRIBUTE>` and `<attribute>` and `<aTTriButE>` all work equally)

### `<ATTRIBUTE>`

This describes a feature that is taken from the instance annotation or from an overlapping annotation of some specified type if the `<TYPE>` element is present. If the `<TYPE>` element is present and is identical to the instance annotation type specified as PR parameter, then the features are taken from the original instance annotation. If the `<TYPE>` element is present and different from the instance annotation type specified for the PR, then the first annotation of that type that overlaps with the instance annotation is used. If there are several such annotations that overlap, the longest is chosen, if there are several of those, a random one is selected. If there is no overlapping annotation, no feature is created for that instance.

### `<ATTRIBUTELIST>`


### NOTES

"Not creating a feature for an instance": machine learning features are created dynamically as they are encountered. For example, if an `<attribute>` specification specifies a type but the training set contains no annotation of that type that overlaps with any of the instance annotations, then the feature or features from that specification are never created and not in the training set. However if some instances contain an overlapping annotation and others do not, then a feature which is created for one instance is not created for a different instance. In that case, the feature is in the training set but will either be treated identical to having value 0.0 in some cases or as a missing value in other cases. If it is treated as a missing value, then what happens exactly depends on the missing value treatment specified for that attribute and on the learning algorithm (because some missing value treatments are not supported by some learning algorithms).
