> **Status:** ✅ Completed   
> **Last Updated:** July 2026



# 01 - Project Setup

## Objective

The objective of this stage was to establish a complete development environment for the research project and understand the overall research workflow before beginning data analysis.

---


## Background

Financial markets contain complex relationships between companies and institutional investors. Traditional financial analysis often studies companies individually, while graph-based methods allow these relationships to be represented as interconnected networks.

This research investigates whether institutional ownership dynamics and common-holder networks provide useful information for understanding or predicting future stock market behavior.

The project will eventually integrate financial data analysis, network science, time-series analysis, and Graph Neural Networks (GNNs).

---

## Development Environment

The following development environment was prepared:

- Visual Studio Code
- Python
- Jupyter Notebook
- Virtual Environment (.venv)

The project repository was organized into separate folders for datasets, notebooks, documentation, figures, research journals, source code, and results.

---

## Project Structure

The repository was organized as follows:

```text
gnn-research/

├── data/
├── docs/
├── figures/
├── journal/
├── notebooks/
├── results/
├── src/
├── README.md
└── .gitignore
```

---

## Installed Libraries

The following Python libraries were installed for the project:

- pandas
- matplotlib
- networkx
- notebook

Additional libraries will be installed later as the project progresses.

---

## What I Learned

During this stage, I learned:

- how to organize a research repository;
- the purpose of a virtual environment (.venv);
- why a `.gitignore` file is necessary;
- the role of a README file;
- how research journals help document scientific work;
- the overall roadmap of a graph-based financial research project.

---

## Reflection

This stage focused on preparing the foundation of the research project rather than conducting data analysis.

A well-organized repository and development environment will make future experiments easier to reproduce and document.

---

## Repository Organization

The repository was designed to separate different types of work:

- `data/` stores financial datasets.
- `notebooks/` contains Jupyter notebooks.
- `journal/` documents the research process.
- `figures/` stores generated plots.
- `docs/` contains research notes and references.
- `results/` stores outputs from experiments.
- `src/` will contain reusable Python modules later in the project.

---

## Outcome

At the end of this stage, the research environment was fully prepared for data exploration and time-series analysis.

The project now has a structured repository that will be maintained throughout the research.

---

## Next Step

Explore the insider transaction dataset, understand its structure, and convert the raw JSON data into a Pandas DataFrame for further analysis.