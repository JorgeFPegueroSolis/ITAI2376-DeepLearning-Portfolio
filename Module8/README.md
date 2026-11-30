# Module 8: Generative Adversarial Networks (GANs)

## What this module taught
- **A timeline of generative AI**, from Deep Dreaming (Google, 2015) to GANs.
- **GANs** (Goodfellow, 2014): a *generator* that turns random noise into fake data and a *discriminator* that tells real from fake, trained against each other in a minimax game until they reach an equilibrium.
- **Training challenges:** mode collapse, instability, vanishing gradients, balancing the two networks and the lack of a single quality metric.
- **The checkerboard artifact problem** from transposed convolutions, and its fixes (upsample + convolution, kernel sizes divisible by stride).
- **GAN variants and applications**, including image segmentation with NVIDIA SPADE.
- **U-Net:** an encoder-decoder with skip connections, originally for biomedical segmentation, now a backbone of Pix2Pix, CycleGAN and diffusion models.
- **Ethics:** deepfakes, copyright, bias amplification, misuse and environmental cost.

## What I learned
- Adversarial training is a good way to get sharp, realistic images, but it is hard to keep stable.
- U-Net's skip connections preserve fine spatial detail that would be lost in the bottleneck, and I saw this idea come back in diffusion models in Module 9.
- Generative power comes with responsibility, because the same technology that creates art can create misinformation.
- Reading: *Generative Adversarial Networks* (Medium).
- I also covered GANs in my Module 3 "Neural Network Zoo" presentation, using the stick insect analogy.

## Assignments
None graded this module.
