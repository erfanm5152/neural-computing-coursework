# Wide and deep networks on Fashion-MNIST

## Problem

Test how depth, width, initializers and optimizers affect an image-classification network.

## Approach

Train wide and deep PyTorch models on Fashion-MNIST. Compare Xavier and He initializers and optimizers including SGD and Adam under the notebook's recorded settings.

```mermaid
flowchart LR
    A["Load Fashion-MNIST"]
    B["Choose architecture and initialization"]
    C["Train with the selected optimizer"]
    D["Compare curves and class errors"]
    A --> B --> C --> D
```

## Results and examples

Read loss and accuracy trajectories together with confusion matrices. Architecture and training settings must match before interpreting the comparison.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, torchvision, NumPy, scikit-learn and Plotly. The notebook downloads Fashion-MNIST.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
