# Category Metrics
After removing O-type stars (temporarily per the view of [[OB-Type Pollution]], overall accuracy increase to about 85%. There remains some categorical difficulties which have less obvious motivation than OB-type stars. Deeper analysis may be both necessary for higher accuracy and useful in resolving how to integrate O-Type stars. Consider the metrics tracked using SKLearn:

***

![Layer-700-700_Learning-E-4_Window-5_Conv-32-10_Category_Validation_Precision](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/38831287-9605-42c2-aafb-1130d9f535bc)

Precision indicates the proportion of labels which are given correctly. Hence, the above plot shows stars G-type star labels by SASSY are the the most likely to be incorrect.

![Layer-700-700_Learning-E-4_Window-5_Conv-32-10_Category_Validation_Recall](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/653d481d-cee3-4f62-a81a-42846898f211)

Recall indicates the proportion of true stars labeled of this type. Here, we see F-Type stars are therefore the most frequently mis-sorted stars by SASSY.

![Layer-700-700_Learning-E-4_Window-5_Conv-32-10_Category_Validation_F1-Score](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/7c378939-05f3-46ff-abbe-d4baebd1d7c5)

The F1 score suggests F- and G-Type are most underperforming types. Conversely, while B-Type stars underperformed in precision, the high recall-rate causes the label to perform higher than F- and G-Type.

## F-type Misclassification

![Layer-700-700_Learning-E-4_Window-5_Conv-32-10_Category_Validation_Contents-G-Type](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/1d94aca8-cede-4bd2-9200-502aca006c6a)

Above, we see the contents of true stars which SASSY labelled as G-Type. F-type stars are very heavily represented (about 75 stars). The tendency of F-Types to drift should therefore be a focus when considering "why do stars drift?".

## B-type Mislabeling

![Layer-700-700_Learning-E-4_Window-5_Conv-32-10_Category_Validation_Contents-B-Type](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/54367235-68b0-4ae6-bcdb-4f7d877b1b59)

Above, we see the contents of true stars which SASSY labelled as B-Type. The lack of a distinct signal from any particular type, and the high recall of B-Type stars suggests focusing on the B-Type label can be a focus for the question "why do drifting stars get pulled to a label?". This is in compliment to the above consideration

Immediately this plot also show an odd behavior where M-Type and G-Type stars have the highest representation in the false positives, although the A-Type stars would be expected to dominant due to their natural similarity (i.e. since the stellar classes can be defined by pure temperature, A-Type would be expected to drift into B-Type more readily, but that is not born out in the analysis).

# Subclass Breakdown

While SASSY is only concerned with sorting to the largest bins, the behavior in the subclasses may contain more information. 


|     Subclass    |Train Correct|Train Wrong|Train Acc.|Test Correct|Test Wrong| Test Acc. |
|-----------------|-------------|-----------|----------|------------|----------|-----------|
|B0.5Iae (185859) |      5      |     0     |   100    |      2     |     0    |    100    |
|B0IVe (5394)     |      2      |     0     |   100    |     na     |    na    |     na    |
|B1Ve (212571)    |      2      |     0     |   100    |     na     |    na    |     na    |
|B2.5Ve (187811)  |      1      |     0     |   100    |     na     |    na    |     na    |
|B2Iaevar (41117) |      2      |     0     |   100    |     na     |    na    |     na    |
|B2III (35468)    |      2      |     0     |   100    |     na     |    na    |     na    |
|B2IV-V (176819)  |     10      |     0     |   100    |      2     |     0    |    100    |
|B2Vne (58343)    |      1      |     0     |   100    |     na     |    na    |     na    |
|B3Ib/II (51309)  |      2      |     0     |   100    |     na     |    na    |     na    |
|B3II (175156)    |      7      |     0     |   100    |     na     |    na    |     na    |
|B3V (29763)      |      6      |     0     |   100    |      3     |     0    |    100    |
|B5 (338529)      |     18      |     0     |   100    |     10     |     0    |    100    |
|B5Ib (191243)    |      4      |     0     |   100    |     na     |    na    |     na    |
|B5III (209419)   |      5      |     0     |   100    |     na     |    na    |     na    |
|B5V (173087)     |      1      |     0     |   100    |     na     |    na    |     na    |
|B6               |    683      |    31     |    95.658|    167     |    17    |     90.761|
|B6IV (174959)    |      1      |     0     |   100    |      1     |     0    |    100    |
|B7IVe (209409)   |      1      |     0     |   100    |     na     |    na    |     na    |
|B8III (220575)   |      4      |     0     |   100    |      1     |     0    |    100    |
|B8IV (171301)    |     10      |     0     |   100    |      2     |     0    |    100    |
|B9               |    753      |    19     |    97.539|    175     |     8    |     95.628|
|B9 (105262)      |      5      |     0     |   100    |     na     |    na    |     na    |
|B9.5V+... (37269)|      7      |     0     |   100    |      5     |     0    |    100    |
|B9III (15318)    |      8      |     0     |   100    |      2     |     0    |    100    |
|B9Vn (177756)    |     14      |     0     |   100    |      5     |     0    |    100    |
|A0               |   1435      |    94     |    93.852|    357     |    29    |     92.487|
|A0p              |     35      |    36     |    49.296|      7     |     7    |     50.000|
|F2               |     78      |    77     |    50.323|     20     |    28    |     41.667|
|F5               |    718      |   102     |    87.561|    159     |    36    |     81.538|
|F9               |    467      |   158     |    74.720|    116     |    41    |     73.885|
|G0               |    366      |    55     |    86.936|    105     |    14    |     88.235|
|G2               |    927      |    91     |    91.061|    230     |    21    |     91.633|
|G5               |     21      |   140     |    13.043|      2     |    28    |      6.667|
|K1               |    263      |    29     |    90.068|     51     |     8    |     86.441|
|K3               |    403      |    13     |    96.875|    106     |     8    |     92.982|
|K5               |    464      |    12     |    97.479|    115     |     4    |     96.639|
|K7               |    372      |    44     |    89.423|     95     |    13    |     87.963|
|M0               |    178      |    30     |    85.577|     46     |     2    |     95.833|
|M0V              |     16      |    23     |    41.026|      1     |     2    |     33.333|
|M1               |    154      |    11     |    93.333|     35     |     5    |     87.500|
|M2               |    192      |     9     |    95.522|     45     |     4    |     91.837|
|M2V              |     13      |     9     |    59.091|      3     |     0    |    100    |
|M3               |    174      |     5     |    97.207|     48     |     5    |     90.566|
|M4               |    139      |    15     |    90.260|     40     |     2    |     95.238|
|M5               |    137      |    10     |    93.197|     44     |     3    |     93.617|
|M6               |    193      |    13     |    93.689|     57     |     4    |     93.443|
|M7               |    130      |     9     |    93.525|     27     |     2    |     93.103|
|M8               |     82      |     5     |    94.253|     17     |     1    |     94.444|
|M9               |     48      |     5     |    90.566|      5     |     2    |     71.429|

Notably, the full spectrum seems to not be covered by the current scale of the data. 