# Persian named-entity recognition

## Problem

Identify named entities in Persian and compare architectures and dataset configurations.

## Approach

Train a custom Transformer and fine-tune a BERT model. Use the separate submitted notebooks for PEYMA and PEYMA combined with ARMAN, preserving token-to-label alignment.

```mermaid
flowchart LR
    A["Load labeled sentences"]
    B["Align tokens and entity tags"]
    C["Train Transformer or fine-tune BERT"]
    D["Measure label quality"]
    A --> B --> C --> D
```

## Results and examples

Interpret per-entity scores and span examples in the context of each split and label mapping.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, transformers and the notebook's evaluation packages. Obtain PEYMA and ARMAN label/token files through the course dataset archive or their authorized sources.

## Submitted artifacts

- [peyma-and-arman.ipynb](peyma-and-arman.ipynb)
- [peyma.ipynb](peyma.ipynb)
