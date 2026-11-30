# Module 4: Convolutional Neural Networks (CNNs)

## What this module taught
- **Why MLPs fail on images:** they lose spatial relationships and need far too many parameters.
- **CNN building blocks:** convolutional layers (filters/kernels producing feature maps), pooling (max/average), stride, padding, activations and fully connected layers.
- **Evolution of CNNs:** LeNet-5 (1998, digit recognition) → AlexNet (2012 ImageNet winner, with ReLU, dropout and data augmentation) → VGG, ResNet and others.
- **Transfer learning:** reusing pretrained models and fine-tuning them for a specific task.
- Computer vision datasets (MNIST, ImageNet and others) and a hands-on CNN lab.

## What I learned
- A convolution slides a small filter across the image, so the same weights are reused everywhere. That is what makes CNNs efficient and gives them automatic feature extraction, from edges in early layers to complex shapes in deeper ones.
- Stride and padding control the output size, trading off detail against speed.
- Dropout and data augmentation fight overfitting.
- Pretrained models are the practical starting point for most vision projects.
- Readings: the original AlexNet paper (NIPS 2012), *An Image is Worth 16x16 Words* (Vision Transformers), and an introduction to image and video understanding.

## Assignment: Explaining weights, bias and activation functions to an eleven-year-old
[`A04_JorgePeguero_ITAI2376.pdf`](A04_JorgePeguero_ITAI2376.pdf): I explained the core ideas of a neuron using a soccer penalty kick:
- **Features/weights:** the goalkeeper's position matters more than what he ate before the match.
- **Bias:** the player shoots even with no information.
- **Activation functions:** Sigmoid (probability of scoring), ReLU (negative decisions are blocked) and Tanh (left/middle/right).

The goal was to make the concepts simple without losing accuracy.
