# Variational Autoencoders (VAE) for Color Image Synthesis

Convolutional Variational Autoencoder (VAE) trained with Evidence Lower Bound (ELBO) loss for color image reconstruction, generative sampling, and smooth latent-space interpolation.

## Key Components
- **`VAE` Architecture**: Convolutional encoder mapping color images to latent mean and log-variance parameters, paired with a transposed-convolution decoder.
- **Reparameterization & ELBO Loss**: Differentiable stochastic sampling (`reparameterize`) optimized with combined reconstruction and KL-divergence terms (`loss_function`).
- **Latent Exploration**: Reconstruction comparisons (`visualize_results`) and smooth linear interpolation between latent vectors (`interpolate_points`).

## Tech Stack
- Python, PyTorch, Torchvision, Torchsummary, NumPy, Matplotlib

## How to Run
Open [`vae_color_image_synthesis.ipynb`](./vae_color_image_synthesis.ipynb) in Jupyter or Google Colab (GPU recommended) and run all cells.
