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

### Experimental design

The preprocessing pipeline maps a Persian email to a token sequence and pads or truncates it to the chosen length. The RNN, LSTM and bidirectional settings vary how they summarize context. The CNN–LSTM variants first collect local sequence patterns before recurrent aggregation. Compare sensitivity with the same split and classification threshold.

## Results and examples

Compare validation and test metrics for the matching model setting. The final analysis discusses example classification errors.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, pandas, NumPy and scikit-learn. Follow the notebook to obtain the labeled messages.

The notebook copy includes the source cells and starts with cleared outputs.

## Data access

The notebook obtains emails.csv through the uploader's [Persian Spam Email dataset on Kaggle](https://www.kaggle.com/datasets/mohamad1dehqani/persian-spam-email).

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)

### Synthetic email preprocessing

The invented subject 'کتاب فردا' can be encoded as the example token IDs 4 and 7. Using zero for the padding token and post-padding to length four gives [4, 7, 0, 0]. The numeric IDs are illustrative. Use the trained tokenizer and the notebook's selected sequence length for model evaluation.
