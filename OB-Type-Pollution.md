# Accuracy Saturation

Early models routinely prematurely saturated. With about 1000 stars be type (7000 total, both of these are split 80-20 between training and validation), a great many configurations saturated at around 75-80% accuracy in the validation data. Increasing training data showed little promise of resolving this deficiency in a preliminary test.

***

![Compared_Validation_Accuracy](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/c794532a-a25a-49bf-b9d9-c696b3e1361f)

(Above) Competing architectures converge in similar fashion. Not shown is the rapidly increasing value of the loss function.

![Combined_Comparison_Validation](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/c8add009-c22e-46ee-8baf-a36f0c71e760)

(Above) Similarly, different optimizers and preprocessing strategies have minimal impact.

![Compare1500](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/d50d6257-e8f4-4021-8936-97ea8e2d993d)

(Above) This plot is generated with 8500 samples (1500 per stellar class) shows no significant improvement (minor note: here there is a rough learning schedule- the latter half has 1/10 of the initial learning rate). Divergence from training accuracy around 10 epochs is common, and has not been well resolved with different scheduled learning strategies in prior cases.

# OB-type Cross Contamination

However, it was noticed the presence of "OB" class stars in the SDSS data. These appeared to be stars that ought be classified as either O- or B-type, which was anticipated to cause misclassification. Using sklearn's classification_report supports this idea:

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

These results are taking from the above case with 10500 samples (1500 per type, 80-20 split between training and validation), where overfitting is certainly creeping in. There are notable deficiencies for O- and B-type stars with high degrees of both false positives and negatives. This ought to be due to cross-contamination between these categories and indeed can be investigated by comparing histograms of how these stars are sorted

    classification_hist = [0, 0, 0, 0, 0, 0, 0]
    for index, star in enumerate(y_true_labels):
        if star == 0:
            classed_as = y_pred_labels[index]
            classification_hist[classed_as] += 1
    print(classification_hist)
    [192, 78, 1, 0, 7, 3, 19]
    
    classification_hist = [0, 0, 0, 0, 0, 0, 0]
    for index, star in enumerate(y_true_labels):
        if star == 1:
            classed_as = y_pred_labels[index]
            classification_hist[classed_as] += 1
    print(classification_hist)
    [95, 174, 9, 1, 12, 2, 7]

Here, it is very clear that the majority of miscategorized stars of the types O and B are swapping between the categories. As anticipated, stars most likely miscategorize into neighboring groups. Below, we can see this with G-type stars (the next most inaccurate type), though it is a problem to see an unexpectedly high number contaminating both O- and B-type categories. This may be due to poor definition of these categories.

    classification_hist = [0, 0, 0, 0, 0, 0, 0]
    for index, star in enumerate(y_true_labels):
        if star == 4:
            classed_as = y_pred_labels[index]
            classification_hist[classed_as] += 1
    print(classification_hist)
    [15, 12, 0, 19, 244, 9, 1]

Regardless, the high impact on O- and B-type stars stands out for further investigation. As OB-type stars were being regarded as among O-Type stars, the immediate test was to omit all O-Type data and observe the impact.

# Analysis Removing O-type

As OB-type stars had been classed with O-type stars, strictly removing them ought to show remarkable improvement in both B-type stars, as well as then the overall accuracy.

***

![Compare1500_No_O](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/fea3a8c7-ea77-4add-a5ea-def229dcd9e0)

(Above) A preliminary test that excluded all samples classified as O-Type. Dataset is 8000 samples (1500 per each of the 6 remaining types, 80-20 split between training and validation), and uses the previously mentioned schedule where the latter half has 1/10 of the initial learning rate. Accuracy shows an increase with this omission.

***

By omitting the O-type stars, there is an immediate visible jump, but this is expected given the dropping of one of the lowest performing classes. We can return to the classification_report:

              precision    recall  f1-score   support

        B (0)      0.80      0.87      0.83       300
        A (1)      0.95      0.91      0.93       300
        F (2)      0.84      0.80      0.82       300
        G (3)      0.81      0.81      0.81       300
        K (4)      0.91      0.94      0.92       300
        M (5)      0.92      0.90      0.91       300

    accuracy                           0.87      1800
    macro avg      0.87      0.87      0.87      1800
    weighted avg   0.87      0.87      0.87      1800

B-Type stars also show a significant improvement relative to the previous situation where OB-type pollution may be a problem for this analysis. While overfitting is present, we still note similarity in B- and G-type being the least accuracy overall. While less suggestive, there may be a strange, remaining cross between these

    classification_hist = [0, 0, 0, 0, 0, 0]
    for index, star in enumerate(y_true_labels):
        if star == 0:
            classed_as = y_pred_labels[index]
            classification_hist[classed_as] += 1
    print(classification_hist)
    [260, 10, 4, 7, 3, 16]
    
    classification_hist = [0, 0, 0, 0, 0, 0]
    for index, star in enumerate(y_true_labels):
        if star == 3:
            classed_as = y_pred_labels[index]
            classification_hist[classed_as] += 1
    print(classification_hist)
    [17, 0, 25, 242, 14, 2]

There remains a strange attraction of G-type stars into the B-type category, there is a much lesser reverse attractions, but additionally an attraction of B-type stars into the M-type category. This may be more of an issue about defining boundaries for future investigation.

# Extent of Issue

O-type stars are extremely rare (estimated at hundreds of a thousandth of one percent of all main sequence stars), leading to a major restriction in the training data. Astroquery finds 6300 stars whose class begins with "O", which was expected to identify O-type stars, and the breadth of types seems limited to cooler temperatures (precisely those that are closest to B-type stars):

|      Class      |      Count      |   Percentage    |
| --------------- | --------------- | --------------- |
|        O        |      2625       |      41.67      |
| O8/O9 (167771)  |      1458       |      23.14      |
|  O8e (188001)   |       341       |       5.413     |
| O9.5Iae (30614) |       122       |       1.937     |
|       OB        |      1754       |      27.84      |

If the OB class is excluded, 4546 entries remain. As for the lack of coverage in subdivisions, other types have full range of coverage in the 0-9 subdivisions, with the exceptions of K6, K8, and K9 (somewhat surprisingly, not G nor at the border of K and G).

# Possible Resolutions

As the data provided defines the border between O- and B-type, it might be fine to omit the OB-type stars.

Data augmentation might be a relevant possibility, but might need to be done carefully (very unsure of this approach).

Combining O- and B-type stars into a single OB-type category would likely behave well and retain broader adaptability.

If the lack of data remains a problem, O-type stars might need to be cut off.

## Pruning OB-type Labels

By removing data labelled with the OB-type, one hopes this could resolve the cross contamination, leaning on well defining the boundary between O- and B-type stars. Here are initial results of an attempt to do so:

***

![Compare_OB_Pruned](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/37a9c9c3-0d4f-4d49-8743-a457a83b8025)

***

              precision    recall  f1-score   support

           0       0.59      0.67      0.63       300
           1       0.58      0.58      0.58       300
           2       0.94      0.92      0.93       300
           3       0.84      0.80      0.82       300
           4       0.81      0.78      0.80       300
           5       0.91      0.91      0.91       300
           6       0.93      0.90      0.92       300

    accuracy                           0.79      2100
    macro avg      0.80      0.79      0.80      2100
    weighted avg   0.80      0.79      0.80      2100

***
    classification_hist = [0, 0, 0, 0, 0, 0, 0]
    for index, star in enumerate(y_true_labels):
        if star == 0:
            classed_as = y_pred_labels[index]
            classification_hist[classed_as] += 1
    print(classification_hist)
    [201, 80, 1, 1, 4, 4, 9]
    
    classification_hist = [0, 0, 0, 0, 0, 0, 0]
    for index, star in enumerate(y_true_labels):
        if star == 1:
            classed_as = y_pred_labels[index]
            classification_hist[classed_as] += 1
    print(classification_hist)
    [102, 173, 9, 2, 7, 1, 6]

***

There is no impact by simply removing OB-type labels. Similar set up as previous modelling is used here in order to be able to draw meaningful comparison. This suggests it may not be possible to include O-type stars safely at this time. Resolving why this is happening may require focusing explicitly on O- and B-type data only. It may be better to suppress O-type stars for now, develop the model and better analytic approaches (better tracking using classification_report throughout training, for example) before attempted to disentangle these categories further.