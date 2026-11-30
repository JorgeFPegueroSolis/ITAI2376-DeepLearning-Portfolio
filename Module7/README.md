# Module 7: Autoencoders and Variational Autoencoders (VAEs)

## What this module taught
- **Autoencoders:** an encoder compresses the input into a latent space (bottleneck), and a decoder reconstructs it. The goal is to minimize reconstruction error.
- **The family:** basic, denoising, sparse, contractive, variational and vector-quantized (VQ-VAE) autoencoders.
- **Limits of basic autoencoders:** they can't generate new examples, their latent space is unorganized, and they may memorize the training data.
- **VAEs:** the encoder outputs a mean (μ) and a variance (σ²), a sample is drawn from that distribution, and the decoder reconstructs from it.
- **The reparameterization trick** (`z = μ + σ·ε`), which keeps training differentiable.
- **The VAE loss:** reconstruction loss + KL divergence, which pulls the latent space toward a standard normal distribution.
- **Transposed convolutions** for upsampling, and their applications and challenges (such as blurry outputs).

## What I learned
- A VAE learns a *distribution* instead of single points, so sampling from the latent space generates new, plausible examples and allows smooth blending between them.
- The loss balances two goals: reconstruct accurately and keep the latent space well organized. The balance between them can be adjusted.
- Transposed convolutions are how a decoder grows a small representation back into an image.
- Readings: articles on autoencoder basics, AE vs. VAE, and VAEs, plus a hands-on notebook on VAEs and transposed convolutions.

## Assignments
None graded this module.
