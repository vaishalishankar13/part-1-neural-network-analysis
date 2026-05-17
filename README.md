## Task 6: Final Reflection

1. Role of Weights and Biases in the Model

Weights and biases are the main learnable parameters of a neural network.
Weights determine the importance of each input feature.
During training, the model updates the weights to reduce prediction error.
Biases help shift the activation function and improve the flexibility of the model.

The basic neuron operation is:
y=f(wx+b)
where:
w = weights
x = input
b = bias
f = activation function
The network learns the optimal weights and biases during training using backpropagation and gradient descent.

2. Why an Activation Function is Required
Activation functions introduce non-linearity into the neural network.
Without activation functions, the neural network would behave like a simple linear model and would not be able to learn complex patterns from the data.

3. Effect of Learning Rate

The learning rate controls how much the model updates its weights during training.

If the learning rate is too high:
Training becomes unstable.
Loss may oscillate or diverge.
The model may fail to converge to an optimal solution.

If the learning rate is too low:
Training becomes very slow.
The model may take too many epochs to learn.
It can get stuck before reaching the best performance.

A balanced learning rate helps the model learn efficiently and stably.

4. Underfitting and Overfitting Analysis

Initially, the model showed signs of overfitting because the training loss decreased continuously while the validation loss stopped improving. This indicated that the model was memorizing training data rather than generalizing well.

To reduce overfitting, techniques such as:
Dropout layers were used.

The final model showed controlled overfitting and achieved a better balance between training performance and validation performance.