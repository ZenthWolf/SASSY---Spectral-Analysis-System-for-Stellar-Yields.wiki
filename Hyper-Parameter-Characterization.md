# Background
Part of the goal of creating SASSY is to become familiar with sensitivity of hyper parameters in machine learning systems. At the current moment, the dataset exhibits different deficiencies per star type when examining subclasses (see the [[Subclass Analysis]]). While this strongly limits ability of SASSY to generalize beyond the current dataset, it does not necessarily account for the performance saturation within the validation data. This creates an opportunity to examine the impact of hyperparameter for different kinds of deficiencies, as exhibited by stellar class.

## Base Model

The base model for this examination is a small, four-layer model:

- A convolutional layer with 32 filters with a kernel size of 32,
- A single layer of 128 nodes (ReLU activation function)
- A dropout layer (with a dropout rate of 0.1)
- The output layer with 6 nodes (softmax activation function)

The initial learning rate is 10^-4

All input spectra are preprocessed with a smoothing over 10 data points.

Keras trains one epoch at a time to allow for characterization. No batching is specified- Keras appears to default to a batch size of 32.

The base model is trained for 5 epochs only at the initial learning rate, then the remaining at 10% of that rate.

# Hyper Parameter Tweaking
## Number of Nodes

![Single_Layer_Accuracy](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/7ae74072-b830-4c36-9ec0-c0494acb09c2)
![Single_Layer_Loss](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/fe5fda0b-07db-4852-903f-7d9f3caa7819)

Increasing complexity correlates with higher performance, but there is a notable saturation in this architecture. While typically larger layers performed better (more notably in minimizing loss) the subsequent gains appear to diminish rapidly between 1/4 and 1/2 of the Base model (between 32 and 64 nodes).