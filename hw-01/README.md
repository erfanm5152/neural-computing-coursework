# Perceptron, Adaline, and nonlinear features

## Problem

Compare two shallow learners when a straight decision boundary fits the data and when it does not.

## Approach

Implement Perceptron and Adaline, train on linear and nonlinear synthetic sets, and add second-order features or an RBF approximation. Compare boundaries and error traces across these settings.

```mermaid
flowchart LR
    A["Generate and standardize a toy dataset"]
    B["Transform features if needed"]
    C["Update Perceptron or Adaline weights"]
    D["Plot decisions and errors"]
    A --> B --> C --> D
```

### Experimental design

Perceptron updates follow misclassified examples, while Adaline updates use a continuous prediction error. Once the original features cannot separate the classes, the second-order and RBF mappings expose different decision surfaces. Compare the pattern of errors before and after changing the feature map.

## Results and examples

Inspect classification regions and learning curves. The plots show how changing the feature mapping changes the decision boundary.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

NumPy, scikit-learn and plotting packages from the notebook. The experiments generate their own data.

The notebook copy includes the source cells and starts with cleared outputs.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
