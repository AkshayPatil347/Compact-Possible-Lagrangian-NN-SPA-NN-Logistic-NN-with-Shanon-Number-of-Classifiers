# Compact-Possible-Lagrangian-NN-SPA-NN-Logistic-NN-with-Shanon-Number-of-Classifiers

Compact Possible Lagrangian NN , SPA NN , Logistic Lagrangian NN with Shannon Number of Classifiers
Also Non Compact (more than one hidden layers) is implemented with Shannon Number of Classifiers
Discussed In https://www.researchgate.net/publication/408118945_Dual_form_of_Feedforward_NN_for_classification (at end) -> this is with Lagrangian Multipliers with binning / Quantization
earlier is with a nonlinear functional form to Lagrangian NN (Sigmoid/tanh)
Discussed in https://www.researchgate.net/publication/409995512_Complete_Comprehensive_Notes_On_SVM_Binary_and_Multiclass_with_ECOC_Matrix_for_SVM_and_NN

Results -> For CIFAR 10 dataset , with all the architechtures training is relatively slow i.e. more number of epochs is required with Shanon NUmber
of classifiers , also the Peak Val Accuracy is roughly 5 percent lower for any architecture if Shanon Number of Classifiers were used 
in place of the One hot encoding or OVR cases , but this can have applications in datasets where number of classes are very high , like in
LLM models (next token prediction) , as Shanon Number of Classifiers just has log_2(Number_of_Classes)

Both SVM (-1 and 1) (requires tanh at the output in the forward for -1 to 1 mapping) and 
One hot Encoding (0 and 1)(requires sigmoid at the output in the forward for 0 to 1) are discussed with MSE loss 
(can also be done respectively without tanh or sigmoid altogether)
Wetson and Watkins Loss (sum over others and relative margin but 
with mapping loss as MSE instead of hinge loss) -> Both perform on par , but MSE is faster than WW in terms of number of epochs for few cases of
the architechtures (like Non-Compact Shanon Number of Classifiers) , also contrararily One hot encoding performs faster than SVM ...

Note -> One more reasons for accuracy to be relatively lesser is that all the 16 possibilities of 2**4 are not fully mentioned in the train and the val , i.e. 
only 10 possibilities of the classes are mentioned in the if statements , so during validation we can assign the remaining bins to a nearest class by bit flip ....

Note -> This method can be thought of as an analogue to multilabel classification , but here it is done for single label multiclass with Shanon Number of classifiers , owing to this 
BCELogitLoss can also be used as the loss function for all approaches and the results can be noted...(if any improvement) 
