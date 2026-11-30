# Module 14: Neural Network Engineering

## What this module taught
- **Matching architecture to the problem.** All networks share the same building blocks (neurons, layers, activations, losses, weights), but different data structures need different architectures.
- **Data structure matters:** images have 2D spatial structure, and text has sequential structure. Flattening either into a 1D vector for a fully connected network destroys that information.
- **CNNs for computer vision** (convolution, pooling, automatic feature extraction, spatial invariance).
- **Weight sharing** (LeCun et al., 1998): reusing the same weights across the data to cut the number of parameters that must be trained, which makes large models affordable.
- **Considerations for choosing an architecture:** complexity, performance, compute, training and inference time, and domain knowledge.

## What I learned
- Architecture choice is an engineering decision. The "house or apartment" analogy from the slides is a good reminder that the same bricks can be arranged differently for different needs.
- Weight sharing and structure-aware architectures are why CNNs and sequence models scale where plain fully connected networks cannot.
- This ties together the ideas from Modules 3–6 (MLPs, CNNs, RNNs and Transformers).

## Assignments
None graded this module. The final project for the course is the [Capstone](../Capstone%20Project%20-%20Research%20Agent/README.md).
