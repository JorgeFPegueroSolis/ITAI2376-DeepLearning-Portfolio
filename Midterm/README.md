# Midterm: Class-Conditioned Diffusion Model

## Files
- [`MD_Report_Jorge_Peguero_ITAI2376.pdf`](MD_Report_Jorge_Peguero_ITAI2376.pdf): written report answering the assessment questions.
- [`MD_Notebook_Jorge_Peguero_ITAI2376.ipynb`](MD_Notebook_Jorge_Peguero_ITAI2376.ipynb): the notebook with the code and outputs.

## What it is about
I built and trained a diffusion model that generates images of CIFAR-style classes (airplane, ship, horse, cat, deer and others) conditioned on a class label, then evaluated the results.

## Key findings
- **Forward diffusion** over 400 steps: the image is still visible at t=25 and practically pure noise by t=200. Noise is added gradually so the model only has to learn a small step at a time.
- **U-Net with skip connections:** the bottleneck captures global context, and the skip connections give the decoder back the fine spatial detail.
- **Class conditioning:** class embedding + time embedding, a "null" mask during training, and **classifier-free guidance** (the model runs with and without the class, and the prediction is pushed toward the conditional one).
- **Training:** loss (MSE between predicted and real noise) fell from 0.1159 to 0.0527 over 20 epochs, with training and validation loss close together, so there was no sign of overfitting. Image quality kept improving after the loss flattened.
- **CLIP evaluation:** 68.5% overall accuracy. Ships were easiest (simple shapes, consistent water/sky backgrounds). Cats and deer were harder (varied backgrounds and textures).
- **Ideas for improvement:** use CLIP to pick the best of N generated images, or use its score to guide generation.

Related module: [Module 9, Diffusion Models](../Module9/README.md).
