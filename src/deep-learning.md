# Neural networks and deep learning

Neural networks are parameterized functions built from layers of simple operations. During training, an optimizer adjusts the parameters to reduce a chosen loss. Deep learning refers to networks with many layers that can learn useful representations from data.

The name "neural network" is inspired by biology, but modern networks are mathematical models and should not be confused with literal models of the brain.

## A simple network

An input is transformed through weighted connections and nonlinear activation functions. The output is compared with a target using a loss function. Backpropagation computes how each parameter contributed to the error; gradient-based optimization updates the parameters.

## Key ideas

- **Parameters:** values learned during training.
- **Layers:** successive transformations of an input.
- **Activation:** a nonlinear function that lets a network represent complex relationships.
- **Loss:** a measure of model error for the training objective.
- **Gradient descent:** an optimization method that adjusts parameters using derivatives.
- **Backpropagation:** an efficient application of the chain rule for computing gradients.
- **Generalization:** performance on new examples, not just training data.

## Architectures

- **Convolutional neural networks (CNNs):** use local, shared filters and have been widely used for image and spatial data.
- **Recurrent networks:** process sequences with state carried between steps; useful historically in speech and language.
- **Transformers:** use attention to combine information across a sequence or set of inputs.
- **Autoencoders:** learn compressed representations by reconstructing inputs.

Architecture choice depends on the data, task, compute, and constraints. A larger network is not automatically better.

## Prerequisites and concept connections

**Prerequisites:** Linear algebra and basic probability are useful. Understanding derivatives and gradient descent makes training easier to follow. Introductory ML concepts such as loss, training, validation, and overfitting are recommended.

**Related concepts:** optimization, representation learning, regularization, convolution, attention, embeddings, GPUs, generative models.

## Learn more

- [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/) — free introductory online book.
- [Dive into Deep Learning](https://d2l.ai/) — interactive, code-oriented textbook.
- [Practical Deep Learning for Coders](https://course.fast.ai/) — free hands-on course.
- [Deep Learning Specialization](https://www.deeplearning.ai/courses/deep-learning-specialization/) — structured course sequence.
- [Mathematics for Machine Learning](https://mml-book.github.io/) — linear algebra, calculus, and optimization foundations.
