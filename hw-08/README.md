# Text-to-SQL on Spider

## Problem

Generate SQL from a natural-language question and determine when schema context improves the result.

## Approach

Compare the model baseline and tuning settings, zero-, one- and few-shot prompts, and retrieval with schema embeddings from MiniLM or BGE. Vary schema representation and input length.

```mermaid
flowchart LR
    A["Select the Spider question and database"]
    B["Build a prompt or retrieve relevant schema"]
    C["Generate SQL"]
    D["Evaluate paired outputs"]
    A --> B --> C --> D
```

### Experimental design

A natural-language question is paired with the schema for its own database. The prompting sections vary how much schema context is supplied. The retrieval section ranks schema descriptions before generation, so a plausible SQL query may still fail if it references the wrong table or column. The submitted outputs include metrics such as exact match and Jaccard similarity. Compare these with paired SQL examples.

![Illustrative text-to-SQL example with a schema and a generated query](schema-grounding.png)

## Results and examples

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, transformers, sentence-transformers and the schema-processing packages in the notebook. Obtain Spider and provide HF_TOKEN locally if a gated model is selected.

Set the HF_TOKEN environment variable before running cells that require Hugging Face authentication.

## Data access

The benchmark is [Spider 1.0 from Yale](https://yale-lily.github.io/spider). Use its original questions and database schemas, and use the same database split when comparing models.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
