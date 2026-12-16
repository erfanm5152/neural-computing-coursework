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

### Experimental design

DCGAN supplies a convolutional baseline. The conditional variant supplies a class label with the noise input. WGAN-GP replaces the discriminator objective with a critic and adds a gradient penalty. The anomaly section uses a different objective and dataset, so read its reconstruction and anomaly evidence independently of generation quality.

## Results and examples

Use generated image grids with the quantitative metrics and read the MNIST anomaly experiment independently of CIFAR-10 generation.

### Calculate one GANomaly score

![Original latent vector and two reconstructed vectors with their mean absolute differences](ganomaly-latent-score.png)

For each image, the submitted scoring function compares the latent encoding of the input with the encoding of the reconstruction. It averages absolute differences across the latent coordinates. The invented close reconstruction in the figure gives 0.025, while the distant reconstruction gives 0.300. Larger scores indicate a larger latent mismatch. Use the archived MNIST experiment to interpret a threshold or an ROC curve. The CIFAR-10 generation sections use visual samples and their own quality comparisons.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, torchvision, scikit-learn, NumPy and plotting libraries. Use the dataset-loading cells and a GPU for full training.

The notebook copy includes the source cells and starts with cleared outputs.

## Data access

The generative comparisons use [CIFAR-10](https://cave.cs.toronto.edu/kriz/cifar.html). The anomaly experiment uses [MNIST](https://www.tensorflow.org/datasets/catalog/mnist).

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
