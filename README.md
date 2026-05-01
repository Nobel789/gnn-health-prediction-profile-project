# GNN Health Prediction with Message Passing Neural Networks

This portfolio project demonstrates a graph-based machine learning workflow using **PyTorch** and **PyTorch Geometric**. The notebook builds intuition for graph data, message passing, graph convolution, pooling, and graph-level classification.

## Project Goal

The goal is to use a Graph Neural Network (GNN) to classify graph-structured health or biomedical data. The included notebook uses the MUTAG graph classification dataset as a small example dataset for learning message passing and graph-level prediction.

## Why This Project Matters

Many healthcare and biomedical problems can naturally be represented as graphs:

- Patients connected to diagnoses, medications, procedures, or visits
- Molecules represented as atoms and bonds
- Medical concepts connected through knowledge graphs
- Patient similarity networks
- Disease progression pathways

Graph Neural Networks are useful because they can learn from both node features and the relationships between nodes.

## Repository Structure

```text
gnn-health-prediction-profile-project/
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── NOTEBOOK_CLEANUP_REPORT.md
├── notebooks/
│   └── mpnn_graph_health_prediction.ipynb
├── src/
│   └── __init__.py
├── data/
│   └── README.md
└── outputs/
    └── .gitkeep
```

## Notebook Contents

The main notebook includes:

1. Introduction to graph data in PyTorch Geometric
2. Creating a graph object using `torch_geometric.data.Data`
3. Loading the MUTAG dataset
4. Splitting graph data into training and test sets
5. Implementing a custom GCN-style message passing layer
6. Building a graph classification model
7. Training and evaluating the model

## Main Tools Used

- Python
- PyTorch
- PyTorch Geometric
- NumPy
- scikit-learn
- Jupyter Notebook

## Setup Instructions

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

> Note: PyTorch Geometric installation can depend on your PyTorch version and operating system. If `pip install -r requirements.txt` does not install PyTorch Geometric correctly, follow the official PyTorch Geometric installation guide for your environment.

## How to Run

Start Jupyter:

```bash
jupyter notebook
```

Then open:

```text
notebooks/mpnn_graph_health_prediction.ipynb
```

Run the notebook from top to bottom.

The MUTAG dataset will be downloaded automatically by PyTorch Geometric into:

```text
data/mutag
```

## Portfolio Summary

This project shows that I can:

- Work with graph-structured data
- Use PyTorch Geometric
- Build a message passing model
- Implement a graph convolution layer
- Train and evaluate a graph classification model
- Present machine learning work in a clean GitHub repository

## Important Notes

This repository is for learning and portfolio demonstration. It does not provide medical advice and should not be used for clinical decision-making.

If adapting this project to real healthcare data, make sure all privacy, security, and data-use requirements are followed.

## Future Improvements

Possible next steps:

- Add experiment tracking
- Compare GCN, GAT, and GraphSAGE models
- Add plots for training and test accuracy
- Add model saving and loading
- Add a separate Python training script
- Use a real permitted healthcare graph dataset
