# Generative adversarial models and image anomalies

## Problem

Compare generators and study whether a reconstruction-based GAN representation detects image anomalies.

## Approach

Train DCGAN, conditional GAN and WGAN-GP on CIFAR-10 and inspect hyperparameters. In a separate MNIST experiment, use GANomaly and compare anomaly scores.

```mermaid
flowchart LR
    A["Load CIFAR-10 or MNIST"]
    B["Train generator and discriminator or anomaly model"]
    C["Sample images or score anomalies"]
    D["Compare the evaluation artifacts"]
    A --> B --> C --> D
```

## Results and examples

Use generated image grids with the quantitative metrics and read the MNIST anomaly experiment independently of CIFAR-10 generation.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, torchvision, scikit-learn, NumPy and plotting libraries. Use the dataset-loading cells and a GPU for full training.

The notebook copy includes the source cells and starts with cleared outputs.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
