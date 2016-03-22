# Frequently Asked Questions

## I've been using the Batch Learning PR and am thinking of switching to the Learning Framework.

The Learning Framework is similar in style to the Batch Learning PR, and offers many similar features, but also differs in some ways. If you are considering switching from using the Batch Learning PR, there are several ways in which you will find the new PR different, and will need to change your application:
- Relation extraction is not explicitly supported, so in order to do this using the Learning Framework, you'd have to do more work to piece together the task from separate classification steps;
- The Batch Learning PR allowed a combined NER/classification task in which entities are not only located but also classified. In the Learning Framework, you'll have to do this as separate tasks, either by learning each type as a separate NER task (recommended) or by doing NER then classifying your entities.
- Training and application are now split into separate PRs. You'll need to pick the right one for the task you are doing.
- The configuration file is similar in style but different in some ways. Many settings are now runtime parameters, so you will need to include these in your app. Aside from that, some of the feature specifications will require small edits. Aside from relations features, everything is included, but in some cases, differently specified;
- If you want to use PAUM, the Batch Learning PR remains the only implementation;
- Evaluation is differently implemented in the Learning Framework PR. Classification accuracy is provided, facilitating parameter tuning, using both cross-validation and hold-out methods, but task evaluation is left to other GATE tools to provide, for example the Corpus QA.