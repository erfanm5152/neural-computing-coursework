# Self-organizing maps and dimensionality reduction

## Problem

Organize high-dimensional features on a map and assess whether neighborhoods or clusters remain interpretable.

## Approach

Implement SOM and a hierarchical SOM, tune the map parameters, and compare projections with PCA and t-SNE. Inspect best-matching units and cluster structure.

```mermaid
flowchart LR
    A["Prepare and encode features"]
    B["Fit a self-organizing map"]
    C["Refine with hierarchical maps or compare projections"]
    D["Interpret occupied cells and clusters"]
    A --> B --> C --> D
```

### Experimental design

Each example maps to the SOM unit whose weight vector is closest, and neighboring units learn from the same example. The map views show different properties, including occupancy and neighborhood distances. Compare the hierarchical refinement and the PCA/t-SNE views by what structure they preserve rather than by matching coordinate scales.

![Illustration of how the best-matching unit and neighboring map units learn](som-learning-step.png)

## Results and examples

Map plots are evidence of neighborhood patterns. Compare the representation and the clustering objective separately.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

NumPy, pandas, scikit-learn and plotting dependencies. Follow the notebook setup and dataset cells.

## Data access

The run reads bank-additional.csv from [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing). Use the matching bank-additional release to preserve the feature schema.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
