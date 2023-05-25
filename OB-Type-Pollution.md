Early models routinely prematurely saturated. With about 1000 stars be type (7000 total), a great many configurations saturated at around 75-80% accuracy in the validation data. Increasing training data showed little promise of resolving this deficiency in a preliminary test.

![Compared_Validation_Accuracy](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/c794532a-a25a-49bf-b9d9-c696b3e1361f)

(Above) Competing architectures converge in similar fashion. Not shown is the rapidly increasing value of the loss function.

![Combined_Comparison_Validation](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/c8add009-c22e-46ee-8baf-a36f0c71e760)

(Above) Similarly, different optimizers and preprocessing strategies have minimal impact.

![Compare1500](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/d50d6257-e8f4-4021-8936-97ea8e2d993d)

(Above) This plot is generated with 8500 samples (1500 per stellar class) shows no significant improvement. Divergence from training accuracy around 10 epochs is common, and has not been well resolved with scheduled learning strategies in prior cases.


However, it was noticed the presence of "OB" class stars in the SDSS data. These appeared to be stars that ought be classified as either O- or B-type, which was anticipated to cause misclassification. 

              precision    recall  f1-score   support

        O (0)      0.59      0.64      0.62       300
        B (1)      0.58      0.58      0.58       300
        A (2)      0.95      0.91      0.93       300
        F (3)      0.86      0.79      0.82       300
        G (4)      0.77      0.81      0.79       300
        K (5)      0.90      0.92      0.91       300
        M (6)      0.89      0.89      0.89       300

    accuracy                           0.79      2100
    macro avg      0.79      0.79      0.79      2100
    weighted avg   0.79      0.79      0.79      2100

![Compare1500_No_O](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/fea3a8c7-ea77-4add-a5ea-def229dcd9e0)

***
