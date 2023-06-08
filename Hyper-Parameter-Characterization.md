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
### Overall Learning
![Single_Layer_Accuracy](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/2d4778d0-1584-46b9-b04c-ae9e434a7b2c)
![Single_Layer_Loss](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/567c2a4a-9713-4783-895a-4bf64bd02b60)

Increasing complexity correlates with higher performance, but there is a notable saturation in this architecture. While typically larger layers performed better (more notably in minimizing loss) the subsequent gains appear to diminish rapidly between 1/4 and 1/2 of the Base model (between 32 and 64 nodes).

### B-Type 

![Single_Layer_BType_F1](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/8d1d7982-d4fd-4488-9d53-c22be60b6771)


B-type stars and labels saw an about equal, large dip in performance at the lowest node count. F1-score only displayed for brevity.

### A-Type
![Single_Layer_AType_Precision](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/1bfaca21-188d-4c00-84c3-b57460e49d3d)
![Single_Layer_AType_Recall](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/ec217c27-5472-4601-bf44-2d1e832012b6)
![Single_Layer_AType_F1](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/960d8946-b1f4-464b-aa5f-1dd8b83ed3f8)

Deficiency in A-type precision is a notably distinct from the smaller drop in recall. The A-Type precision and recall was typically good in the Base system. As [[seen|Subclass Analysis]], A-Type stars and labels generally performed well due to the high density in the dataset (with poor generalization expected if deployed beyond the testing environment)

### Recommendation

Maintaining 128 nodes is reasonable, while considering dropping to 64 nodes as tolerable.

## Activation Function

![Activation_Accuracy](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/1c2e7ae4-40ef-4f1e-b2d2-b91140f3e2fa)
![Activation_Loss](https://github.com/ZenthWolf/SASSY---Spectral-Analysis-System-for-Stellar-Yields/assets/56896547/ad275ae5-eff5-4c4b-aede-85e21b0c2226)

Different Activation functions seem to act very closely in behavior with SASSY. The worst of these appear to be the Scaled Exponential Linear Unit (SELU) and "Leaky" Rectified Linear Unite (Leaky ReLU) with a very high alpha = 0.5. Very low alpha performed best, possibly marginally better than the base ReLU, but all discrepancies are slight at best.

Recommendation: Maintain ReLU, consider slightly Leaky ReLU in future architecture.

