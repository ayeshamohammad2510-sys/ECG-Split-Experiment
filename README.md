# ECG-Split-Experiment
## Independent Research

#### The main idea:
Two computers will be trained to read heartbeats and spot abnormal ones. Both provided with a single data set, one model, trained twice. One will be trained with the 'honest, proper' way while the other one will be trained the 'improper, sloppy' way.


#### The issue:
When a model is provided with the heartbeats, it learns the patterns of the unique heartbeats of every patient and can recognize it. So when it is tested by shuffling the same data set, the computer remembers the labels and is able to accurately identify the issues. It is not trained instead has memory stored. Now when the same computer is used on a new patient, it would be unable to do its work properly. So now accuracy falls and so does precision. 

#### Main Terminologies Used:
*F1 score:* A single number combining precision and recall. Useful for comparing one class across your two splits.

*Macro-F1:* The average of the F1 scores of all five classes, counting each class equally regardless of how rare it is. This is your headline metric, because it refuses to let the N class hide everything else.

*Confusion matrix:* A grid showing what was mistaken for what. Rows are the truth, columns are the prediction. The diagonal is correct answers; everything off it is an error, and the pattern of errors is usually the most interesting thing you have

*Random seed:* A number that fixes the 'random' choices a program makes, so your run can be reproduced exactly. 

*Five Beat Types:* Different heartbeat labels as per international standards (ANSI,AAMI EC57) including N class, a normal beat; S class, an early beat above ventricles; V, an early beat in ventricles; F, a normal and ventricular beat occurring together; Q, unclassifiable.
