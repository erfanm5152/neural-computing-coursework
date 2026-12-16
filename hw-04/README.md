# Convolutional architecture and Grad-CAM

## Problem

Measure how architecture depth and regularization affect a CNN and visualize which regions influence a prediction.

## Approach

Compare CNNs with different depths, inspect gradients, test dropout, weight decay and batch normalization, and include ResNet18 transfer learning and Grad-CAM.

```mermaid
flowchart LR
    A["Prepare image batches"]
    B["Train the baseline and CNN variants"]
    C["Inspect gradients and class metrics"]
    D["Render Grad-CAM on selected examples"]
    A --> B --> C --> D
```

### Experimental design

Depth, dropout, weight decay and normalization are separate experimental variables. Compare training and validation curves to distinguish optimization effects from generalization. Grad-CAM localizes influential spatial regions for a chosen class score. Use it alongside the actual class and the prediction when examining an error.

![Illustration of how class gradients produce a Grad-CAM overlay](gradcam-method.png)

## Results and examples

Use learning curves to evaluate training and Grad-CAM as a localization example for individual predictions.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, torchvision, NumPy and plotting dependencies. The notebook contains the image dataset setup.

## Data access

The CNN experiments load [CIFAR-10](https://cave.cs.toronto.edu/kriz/cifar.html) through torchvision.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
