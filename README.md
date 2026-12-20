# Synthetic Data Generation using Python and SDV

## Overview

This project demonstrates how to generate synthetic tabular data locally using the **Synthetic Data Vault (SDV)** library and its **Gaussian Copula Synthesizer**.

Synthetic data attempts to reproduce the useful statistical properties of an original dataset without simply copying its records. It can help with dashboard prototyping, SQL development, Python analysis and testing AI-assisted workflows.

## Workflow

1. Install the required libraries.
2. Load and inspect a local CSV.
3. Detect, update and validate metadata.
4. Train a Gaussian Copula Synthesizer.
5. Generate 100 synthetic records.
6. Export the synthetic dataset locally.

## Getting started

Install the dependencies in your Python environment:

```bash
python -m pip install sdv pandas graphviz
```

Install the [Graphviz system application](https://graphviz.org/download/) for metadata visualization.

Open [synthetic_data_generation.ipynb](synthetic_data_generation.ipynb) in Jupyter Notebook, JupyterLab or VS Code. Use your own authorized CSV with numeric `id` and `attrition` score columns. Replace the labelled path placeholders in the notebook and run the cells in order.

| Placeholder | Required local path |
| --- | --- |
| `PATH_TO_INPUT_FOLDER` | Input CSV's containing folder |
| `PATH_TO_INPUT_CSV_FILE` | Full input CSV path |
| `PATH_TO_GRAPHVIZ_BIN_FOLDER` | Graphviz bin folder containing the executable |
| `PATH_TO_SAVE_METADATA_JSON_FILE` | Full destination path ending in `metadata.json` |
| `PATH_TO_SAVE_SYNTHETIC_CSV_FILE` | Full destination path ending in `synthetic_data.csv` |

Use an existing destination folder. SDV API behavior can vary between releases; this notebook retains the original dictionary-based API.

## Repository contents

```text
synthetic_data_generation.ipynb
README.md
```

The original and generated datasets are not included. Metadata and the synthetic CSV are generated locally when the notebook is run.

## Important considerations

Synthetic data does not guarantee privacy or statistical accuracy. Validate its distributions, business rules and privacy risks before using or sharing it. Treat real identifiers carefully; the numerical ID treatment in the example does not guarantee unique output IDs.

Do not commit confidential source CSVs, unapproved synthetic data, private metadata or sensitive notebook outputs.

## Technologies

- Python
- pandas
- Synthetic Data Vault (SDV)
- Gaussian Copula
- Graphviz
- Jupyter Notebook

## References

- [SDV documentation](https://docs.sdv.dev/sdv)
- [Gaussian Copula Synthesizer](https://docs.sdv.dev/sdv/modeling/single-table-synthesizers/gaussiancopulasynthesizer)
