# Synthetic Data Generation using Python and SDV

## Overview

Confidential datasets often contain information that cannot be shared directly for data analysis, dashboard development, or testing. Synthetic data provides an alternative by generating artificial records that aim to reproduce useful statistical characteristics of an original dataset.

This project demonstrates a local synthetic data generation workflow using **Synthetic Data Vault (SDV)** and the **Gaussian Copula Synthesizer**.

The notebook explains both the underlying concepts and the purpose of each code block. The approach is applicable to structured, single-table CSV datasets from domains such as finance, retail, healthcare, and business operations, with appropriate metadata and dataset-specific adjustments.

## Objectives

- Understand synthetic data and its applications.
- Load and inspect a local CSV dataset.
- Understand, detect, review, and validate metadata.
- Learn how Gaussian Copula models distributions and relationships between columns.
- Generate and export artificial records while considering data privacy.

## Workflow

```text
Install libraries
       |
Load and inspect the source dataset
       |
Detect, review and validate metadata
       |
Train the Gaussian Copula Synthesizer
       |
Generate synthetic data
       |
Review and export the synthetic CSV
```

## How Gaussian Copula Works

A Gaussian Copula synthesizer attempts to learn two important aspects of tabular data:

1. **Individual distributions:** How values are distributed within each modeled column.
2. **Dependence between columns:** How values in different columns tend to vary together.

The model transforms values onto a common Gaussian scale, estimates their dependence, samples new combinations, and transforms the sampled values back toward their original distributions.

For example, instead of generating order quantity and order amount independently, a synthetic data model can attempt to preserve their relationship.

The goal is statistical resemblance, not exact duplication. The quality of the generated data needs to be evaluated for its intended use.

## Technologies Used

| Library / Tool | Purpose |
| --- | --- |
| Python | Project implementation |
| pandas | Tabular data handling |
| SDV | Metadata management and synthetic data generation |
| Gaussian Copula | Statistical modeling and sampling |
| Graphviz | Metadata visualization |
| Jupyter Notebook | Code and concept documentation |

## Installation

Install the required libraries in your local Python environment:

```bash
python -m pip install sdv pandas graphviz
```

For metadata visualization, install the [Graphviz system application](https://graphviz.org/download/) as well. The Python package alone does not include the required executable.

SDV API behavior may vary across releases. The notebook retains the dictionary-based interface used in the original implementation.

## How to Run the Project

1. Open [synthetic_data_generation_explained.ipynb](synthetic_data_generation_explained.ipynb) in Jupyter Notebook, JupyterLab, or VS Code.
2. Use an authorized local input CSV.
3. Replace the path placeholders listed below.
4. Review the inferred metadata and adapt the example-specific column references and semantic types to your dataset.
5. Execute the notebook cells in sequence.
6. Evaluate the generated records and keep the output local until it has been approved for any intended disclosure.

### Path Configuration

| Placeholder | Required local path |
| --- | --- |
| `PATH_TO_INPUT_FOLDER` | Folder containing the original CSV |
| `PATH_TO_INPUT_CSV_FILE` | Full path to the original CSV file |
| `PATH_TO_GRAPHVIZ_BIN_FOLDER` | Graphviz bin directory containing the `dot` executable |
| `PATH_TO_SAVE_METADATA_JSON_FILE` | Full destination path for the metadata JSON file |
| `PATH_TO_SAVE_SYNTHETIC_CSV_FILE` | Full destination path for the synthetic CSV file |

Ensure that destination directories exist. Use a different output path from the original input CSV.

The demonstration generates 100 records. The sampling row count can be adjusted for a different use case.

### Using Other Datasets

The conceptual workflow is reusable across structured, single-table datasets. However, the existing example contains an `id`-specific inspection and metadata update. Adapt or skip these example-specific operations if they do not apply.

Review the meaning of each column before training. Numerical values, categories, dates, identifiers, and personal information may require different semantic data types and generation strategies. Retaining all columns does not require preserving original sensitive values.

Multi-table relationships, sequential data, complex business rules, and sensitive text may require additional handling.

## Use Cases

- SQL query development and testing
- Dashboard prototyping
- Python data analysis and workflow testing
- Training and demonstrations
- AI-assisted analytical development using approved artificial data

## Data Privacy and Limitations

The SDV workflow is intended for local processing and contains no explicit external AI API request. However, ordinary Gaussian Copula synthesis does **not** guarantee data anonymity or absence of disclosure risk.

- Use an authorized local environment.
- Review identifiers and sensitive columns when configuring metadata.
- Evaluate generated data for statistical quality, business-rule compliance, and privacy risks.
- Do not publish confidential source data, private metadata, or unapproved synthetic records.
- Clear Jupyter Notebook cell outputs before committing the notebook to GitHub.

The notebook is a demonstration of the core synthesis workflow. It does not implement an automated privacy audit or publication approval gate.

## Repository Structure

```text
synthetic_data_generation_explained.ipynb
README.md
```

The source dataset, metadata JSON and synthetic CSV are intentionally not included in the repository. They are handled locally when running the notebook.

## References

- [Synthetic Data Vault (SDV)](https://docs.sdv.dev/sdv)
- [SDV Metadata API](https://docs.sdv.dev/sdv/integration/metadata/metadata-api)
- [Gaussian Copula Synthesizer](https://docs.sdv.dev/sdv/modeling/single-table-synthesizers/gaussiancopulasynthesizer)
- [SDMetrics Privacy Evaluation](https://docs.sdv.dev/sdmetrics/data-metrics/privacy)
