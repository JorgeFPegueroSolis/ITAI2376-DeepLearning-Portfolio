# Module 1: Introduction to Deep Learning

## What this module taught
- **The AI hierarchy:** Artificial Intelligence ⊃ Machine Learning ⊃ Deep Learning ⊃ Generative AI (foundation models pretrained on huge corpora).
- **Traditional ML vs. Deep Learning:** how to choose based on data size, task complexity, compute resources and the need for interpretability.
- **A short history** of deep learning: the perceptron in the 1940s, the big-data and GPU boom of the late 2000s, and today's architectures.
- **Foundational concepts:** the biological vs. artificial neuron, activation functions, loss functions and backpropagation.

## What I learned (from my notes)
- A neural network has an **input layer**, **hidden layers** that learn features automatically, and an **output layer**.
- **Deep learning is not always the answer.** For tabular data, gradient boosting (XGBoost, LightGBM, CatBoost) usually beats neural networks. Deep learning wins on unstructured data (images, audio, text) because it extracts features layer by layer instead of needing hand-coded ones.
- **Start simple (Occam's razor).** A logistic regression or random forest that gets 94% in seconds beats a neural network that gets 95% after weeks of tuning and a large cloud bill. Maintenance, monitoring and debugging costs matter too.
- **An artificial neuron** is `inputs × weights + bias → activation → one output`. I implemented it as a small Python class. Each neuron has its own weights, and each layer receives the *previous layer's outputs*, not the raw input. Layers can grow or shrink; only the output layer size is fixed by the task.
- **Activation functions:** ReLU for hidden layers, Sigmoid for binary outputs, Tanh for zero-centered values, Linear for regression outputs.
- **Learning = backpropagation + gradient descent.** The chain rule traces the error backward, and weights are nudged by `w ← w − η·∂L/∂w`. I worked through the math and a NumPy example. I also compared batch, mini-batch and stochastic gradient descent, and the problems of learning rate and local minima.

## Assignments
None graded this module.

## Materials
Course slides (Module 01 – Deep Learning) and my Obsidian notes (*Deep Learning.md*).
