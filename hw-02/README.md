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

### Experimental design

The wide model allocates more units per layer, while the deep model uses more successive transformations. Keep architecture comparisons distinct from initialization and optimizer experiments. Examine accuracy and loss jointly and inspect which visually similar classes are confused.

## Results and examples

Read loss and accuracy trajectories together with confusion matrices. Architecture and training settings must match before interpreting the comparison.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, torchvision, NumPy, scikit-learn and Plotly. The notebook downloads Fashion-MNIST.

## Data access

The notebook downloads the standard train and test partitions of [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist). It creates a separate validation subset for the comparison.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
