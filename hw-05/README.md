# Recurrent and hybrid spam classifiers

## Problem

Classify spam and measure how sequence length and embedding or hidden width affect the result.

## Approach

Build a token vocabulary and train Simple RNN and LSTM baselines, then compare bidirectional LSTM and CNN–LSTM. Vary sequence length, embedding dimension, hidden dimension and dropout.

```mermaid
flowchart LR
    A["Tokenize and pad messages"]
    B["Train recurrent or convolutional-recurrent classifier"]
    C["Vary one setting at a time"]
    D["Analyze metrics and errors"]
    A --> B --> C --> D
```

## Results and examples

Compare validation and test metrics for the matching model setting. The final analysis discusses example classification errors.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, pandas, NumPy and scikit-learn. Follow the notebook to obtain the labeled messages.

The notebook copy includes the source cells and starts with cleared outputs.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
