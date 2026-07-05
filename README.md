# Fraud Detector Data Exploration

This project explores a heuristic-based approach to detecting fraudulent transaction chains (such as money laundering or smurfing) using synthetic financial data. The exploration is contained within a Jupyter Notebook.

## Overview

The notebook `01_explore_data.ipynb` simulates a realistic scenario involving legitimate transactions and hidden but structured fraudulent transaction chains. It aims to identify the fraudulent nodes and edges using statistical anomalies and directed graphs.

### Key Steps:
1. **Synthetic Data Generation**: 
   - Creates a set of 50 accounts and generates 1000 normal random transactions.
   - Injects targeted "fraud chains", where money is sent across multiple accounts in sequence (with minor value deductions at each hop).

2. **Stage 1 (Statistical Anomaly Detection)**:
   - Evaluates each sender's average transaction amount.
   - Flags transactions that exceed an aggressive threshold (e.g., 3x the average of the sender's standard transactions, excluding the current transaction to prevent self-skewing).

3. **Stage 2 (Graph-based Chain Confirmation)**:
   - Uses the `networkx` library to map flagged transactions into a MultiDiGraph.
   - Confirms fraud by looking for sequential occurrences of Stage 1 anomalies across accounts (i.e., Account A sends an anomalously large amount to B, and B quickly sends an anomalously large amount to C).

4. **Evaluation**:
   - Calculates Precision and Recall at each stage to observe how the filtering mechanism minimizes False Positives while maximizing True Positives.
   - Highlights the trade-offs in catching sophisticated chains versus catching independent one-off anomalies.

5. **Visualization**:
   - Uses `matplotlib` to render the localized confirmed directed fraud network and saves the output to `fraud_chains.png`.

## Requirements

The project runs in Python 3 and uses the following core libraries:
- `pandas`
- `networkx`
- `matplotlib`

## Getting Started

1. Activate your virtual environment:
   ```bash
   venv\Scripts\activate
   ```
2. Install dependencies (if not already installed):
   ```bash
   pip install pandas networkx matplotlib jupyter
   ```
3. Run the Jupyter Notebook:
   ```bash
   jupyter notebook 01_explore_data.ipynb
   ```
