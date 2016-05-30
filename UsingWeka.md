# Using Weka 

Weka (http://www.cs.waikato.ac.nz/ml/weka/) is a collection of Machine Learning and other tools, implemented in Java. However Weka cannot be directly integrated in the LearningFramework plugin because its license (GPL) is not compatible with the license of other projects used by the plugin, and with the license of the plugin itself. 

Instead, the use of Weka is possible by running everything related to Weka externally, in a separate process (and separate VM): 
* For training, the training data can be exported using the [[LF_Export]] PR and choosing the EXPORTER_ARFF_CLASS or EXPORTER_ARFF_REGRESSION exporters. Then, a model can separately be trained using Weka.
* Alternately, the [[LF_TrainClassification]] or [[LF_TrainRegression]] PRs can be used to automatically export the training data as an ARFF file, and use weka-wrapper (see below) to externally train a model
* For application, the [[LF_ApplyClassification]] or [[LF_ApplyRegression]] PRs use the wek-wrapper (see below) to start a separate program which accepts data from the PR, classifies it and sends the classification back the the PR.

## weka-wrapper

The weka-wrapper (https://github.com/GateNLP/weka-wrapper) software is necessary to apply a model or to automatically train a model from inside the LearningFramework.

The following steps are needed to prepare weka-wrapper for use with the LearningFramework:
* Install weka-wrapper
* Make sure the weka-wrapper commands work on your system
* Tell the LearningFramework how to run the weka-wrapper commands

### Installing weka-wrapper

### Making sure the weka-wrapper commands work

### Telling the LearningFramewor how to run weka-wrapper commands