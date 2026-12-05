# Contractive Autoencoder (CAE) Representation Learning

Implementation and evaluation of Contractive Autoencoder (CAE) and UNet-based autoencoder architectures for unsupervised representation learning on MNIST.

## Key Components
- **`UNetAutoencoder`**: Encoder-decoder architecture with skip-style bottleneck compression (`encode`, `decode`, `forward`).
- **Contractive Regularization**: Penalizes the Frobenius norm of the encoder Jacobian to learn representations invariant to small input perturbations.
- **Data & Diagnostics**: MNIST image export/loading (`save_mnist_as_images`, `get_mnist_loaders`) and training curve plotting (`plot_loss_history`).

## Tech Stack
- Python, PyTorch, Torchvision, Torchinfo, Scikit-Learn, SciPy, NumPy, Matplotlib

## How to Run
Open [`contractive_autoencoder.ipynb`](./contractive_autoencoder.ipynb) in Jupyter or Google Colab and run cells sequentially.
