# LF_ApplyClassification Processing Resource

The classification application PR allows you to apply a classifier you already learned using the classification training PR. The PR has no init time parameters. Here are the runtime parameters:

* algorithmParameters—At application time, this runtime parameter is a catch-all for various currently undocumented switches that don't warrant their own parameter.
* confidenceThreshold—Although it's a better idea to tune your model appropriately, so it assigns the correct class, in some cases you might find it helpful to tweak performance by applying a threshold on the confidence, for example to make your classifier more or less conservative. The utility of this depends on the quality of the confidence score assigned by the algorithm you chose at training time.
* dataDirectory—Where is the model that you want to use saved on disk?
* inputASName—Input annotation set containing attributes
* instanceType—Annotation type to classify
* outputASName—Where to put the new classifications. Leave blank to put them on the instance.
* sequenceSpan—For sequence classifiers only--the sequence span you gave at training time (or equivalent).
* targetFeature—Which feature to write the classification onto. Leave blank to put it in the feature that was learned at training time.
