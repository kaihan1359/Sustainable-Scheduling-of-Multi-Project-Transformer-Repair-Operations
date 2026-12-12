# Sustainable Scheduling of Multi-Project Transformer Repair Operations: A Bi-Level Optimization and Genetic Algorithm Framework with Workforce and Energy Assessments

Python source code and reproducibility materials for the research study **Sustainable Scheduling of Multi-Project Transformer Repair Operations: A Bi-Level Optimization and Genetic Algorithm Framework with Workforce and Energy Assessments**.


[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaihan1359/Sustainable-Scheduling-of-Multi-Project-Transformer-Repair-Operations/blob/main/main_experiment.ipynb)

## Overview

This repository provides the computational implementation of a scheduling model for coordinating multiple transformer repair projects.

The model considers repair activities, precedence relationships, workforce skills, machine availability, and resource allocation.

A Genetic Algorithm (GA) is implemented to obtain scheduling solutions and minimize the overall completion time (Makespan), while considering workforce assignment priorities.

## Repository Structure

```text
Sustainable-Scheduling-of-Multi-Project-Transformer-Repair-Operations/
│
├── README.md
├── requirements.txt
├── main_experiment.ipynb
│
└── data/
    ├── Needs.xlsx
    ├── Priority.xlsx
    └── README.md
```

## Input Data

The `data` directory contains two Excel files required to execute the computational model:

- **Needs.xlsx**: Input data describing the requirements of transformer repair activities.
- **Priority.xlsx**: Input data describing workforce assignment priorities.

Both files are required to run the computational experiments.

## Computational Method

The proposed scheduling approach is implemented in Python using a Genetic Algorithm.

The computational model includes:

- Multiple transformer repair projects.
- 39 repair activities.
- Workforce skill constraints.
- Machine and equipment resource constraints.
- Activity precedence relationships.
- Workforce assignment priorities.

## Requirements

The required Python packages are listed in `requirements.txt`.

Install the dependencies using:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone or download this repository.
2. Install the required Python packages.
3. Open the Jupyter Notebook.
4. Ensure that the two Excel input files are available in the `data` directory.
5. Run the notebook cells sequentially.

The notebook is also intended to be executed using Google Colab.

## Reproducibility

All necessary input datasets and the computational implementation are provided in this repository to support reproducibility of the research experiments.

## Citation

If you use this code in your research, please cite the associated research paper.

**Paper title:** Sustainable Scheduling of Multi-Project Transformer Repair Operations: A Bi-Level Optimization and Genetic Algorithm Framework with Workforce and Energy Assessments

Bibliographic information will be added after publication.

## License

This project is distributed under the MIT License.
