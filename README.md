# AI-Driven-Retail-Inventory-and-Replenishment

A data science project exploring retail demand forecasting and inventory replenishment using historical sales data and the M5 forecasting dataset. The repository brings together dataset analysis, notebook-based experiments, model-related work, source code, and application components to support data-driven inventory decisions.

## Problem Statement

Retailers must balance product availability against the cost of holding excess inventory. Demand varies across products, stores, and time, making replenishment decisions challenging. This project explores how historical retail data and predictive analytics can inform those decisions.

## Project Objectives

- Explore historical sales and calendar-related data.
- Investigate demand patterns and forecasting approaches.
- Support inventory planning and replenishment decisions using demand estimates.
- Organize analytical experiments, model resources, and application code in a reproducible project structure.

These are project objectives, not claims of measured business improvements.

## Conceptual Workflow

```mermaid
flowchart LR
    A[Retail sales and calendar data] --> B[Data exploration and preparation]
    B --> C[Forecasting experiments]
    C --> D[Demand estimates]
    D --> E[Inventory planning]
    E --> F[Replenishment decisions]
```

The diagram represents the intended analytical workflow rather than a verified production architecture.

## Dataset

The repository includes an `m5-forecasting-accuracy/` directory associated with the M5 forecasting challenge. The M5 dataset is designed for hierarchical retail sales forecasting and provides historical unit sales, calendar information, and selling prices.

Dataset reference: [M5 Forecasting - Accuracy (Kaggle)](https://www.kaggle.com/competitions/m5-forecasting-accuracy)

## Technology Stack

| Technology | Role |
| --- | --- |
| Python | Data analysis and project development |
| NumPy | Numerical computing |
| Jupyter / IPython | Interactive analytical experiments |
| Git and GitHub | Version control and collaboration |

## Repository Structure

```text
AI-Driven-Retail-Inventory-and-Replenishment/
├── app/
├── data/
├── datasetAnalysis/
├── m5-forecasting-accuracy/
├── model/
├── notebooks/
├── src/
├── AI_Retail_2.ipynb
├── AIretail.ipynb
├── AIretail3.ipynb
├── calender_dataset.ipynb
├── Module_A.pdf
├── requirements.txt
├── .gitattributes
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/pranavkagrawal02/AI-Driven-Retail-Inventory-and-Replenishment.git
cd AI-Driven-Retail-Inventory-and-Replenishment
```

### 2. Create a virtual environment

Use Python 3.11 or newer, subject to compatibility with the pinned dependencies.

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The repository's dependency list includes NumPy and Jupyter kernel components. Additional packages may be required by individual notebooks; check their imports before execution.

### 4. Explore the notebooks

Open the repository in VS Code with the Python and Jupyter extensions installed, select the virtual environment as the notebook kernel, and review the following files:

- `calender_dataset.ipynb` — calendar-related analysis notebook.
- `AIretail.ipynb` — retail analytics notebook.
- `AI_Retail_2.ipynb` and `AIretail3.ipynb` — additional retail analytics experiments.
- `notebooks/` and `datasetAnalysis/` — additional analytical resources.

Check dataset paths and notebook prerequisites before running cells. Review `Module_A.pdf` for additional project documentation.

## Business Applications

Potential applications of this work include demand-aware stock planning, identification of seasonal sales patterns, reduction of stockout risk, and improved replenishment planning. These benefits require validation against actual forecast performance and inventory outcomes.

## Future Scope

- Compare forecasting methods using consistent time-based validation.
- Evaluate forecast accuracy using suitable retail forecasting metrics.
- Incorporate lead times, safety stock, and service-level targets into replenishment decisions.
- Evaluate inventory outcomes through simulation or historical backtesting.
- Develop a documented application interface for decision support.

