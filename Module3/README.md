# Module 3: Neural Network Basics

## What this module taught
- Where neural networks fit within AI, ML and deep learning.
- The components of a network: neurons (perceptrons), layers, **weights**, **biases** and **activation functions** (ReLU, Sigmoid, Tanh, Softmax).
- **Training:** forward propagation → loss function → backpropagation → optimizer (SGD, Adam) → repeat until convergence.
- **Loss functions** by task: cross-entropy for classification, MSE/MAE/Huber for regression, and how the output activation pairs with the loss.
- **Model evaluation:** underfitting, overfitting and the optimum between them.
- **Hyperparameter tuning:** learning rate, batch size, epochs, architecture.

## What I learned
- Weights decide how much each input matters; bias lets a neuron fire even when the inputs are zero.
- The output layer, activation and loss function have to match the problem: Softmax + cross-entropy for multi-class, Sigmoid + binary cross-entropy for binary, Linear + MSE for regression.
- Different architectures solve different problems. I summarized the main ones as a "zoo" of animals (see the assignment).
- I also watched Daniel Bourke's code-first TensorFlow video, which showed the same concepts as working code.

## Assignment: Neural Network Zoo
[`A03_JorgePeguero_ITAI2376.pdf`](A03_JorgePeguero_ITAI2376.pdf): a presentation that maps each architecture to an animal:

| Architecture | Animal | Why |
|---|---|---|
| FNN | Rhino | Charges in one direction only |
| CNN | Mantis shrimp | The most advanced visual system in nature |
| RNN | Elephant | Famous for memory |
| Transformer | Octopus | Sees the whole sequence; each tentacle is an attention head |
| GAN | Stick insect | Mimics reality |

I took a deeper look at **GANs** (generator vs. discriminator), including NVIDIA's StyleGAN and GauGAN as real-world applications, and a list of advantages and disadvantages.
