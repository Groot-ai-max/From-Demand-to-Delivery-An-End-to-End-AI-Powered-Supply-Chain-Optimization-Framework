# From Demand to Delivery: An End-to-End AI-Powered Supply Chain Optimization Framework

> **An integrated artificial intelligence framework for end-to-end supply chain optimization combining Machine Learning, Reinforcement Learning, Operations Research, Explainable AI, Network Science, and Mathematical Optimization.**

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-XGBoost%20%7C%20LightGBM-green)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-LSTM%20%7C%20PyTorch-red)
![Reinforcement Learning](https://img.shields.io/badge/Reinforcement%20Learning-PPO%20%7C%20A2C%20%7C%20DDPG-orange)
![Optimization](https://img.shields.io/badge/Optimization-OR--Tools%20%7C%20MILP-purple)
![Explainable AI](https://img.shields.io/badge/XAI-SHAP-yellow)
![License](https://img.shields.io/badge/License-MIT-brightgreen)

---

# Overview

Modern supply chains generate enormous volumes of operational data while simultaneously facing increasingly complex planning and optimization challenges. Traditional optimization techniques often solve individual problems independently, making it difficult to coordinate decisions across procurement, inventory management, production, transportation, and distribution.

This project presents an **end-to-end AI-powered Supply Chain Optimization Framework** that integrates machine learning, deep learning, reinforcement learning, operations research, explainable AI, and network science into a unified decision-support system.

The framework models the complete supply chain lifecycle—from forecasting customer demand to selecting suppliers, planning production, optimizing transportation, and evaluating overall operational performance through reinforcement learning-based simulation.

Unlike isolated optimization projects, this repository demonstrates how multiple AI-driven decision modules can operate together as a complete intelligent supply chain planning framework.

---

# Problem Statement

Given uncertain customer demand, multiple suppliers, production constraints, transportation limitations, and dynamic operational risks, determine optimal decisions that simultaneously maximize customer service while minimizing operational costs across the entire supply chain.

The framework addresses decisions involving:

- 📈 Demand Forecasting
- 📦 Inventory Optimization
- 🏭 Production Scheduling
- 🚚 Transportation Optimization
- 🤝 Intelligent Supplier Selection
- 📊 Portfolio Optimization
- 🎮 Reinforcement Learning-based Supply Chain Control
- 🌐 Network-based Supplier Analysis
- 🔍 Explainable AI for Procurement Decisions

---

# Supply Chain Pipeline

```

Customer Demand
│
▼
Demand Forecasting
│
▼
Inventory Optimization
│
▼
Supplier Selection
│
▼
Production Scheduling
│
▼
Transportation Optimization
│
▼
End-to-End RL Supply Chain Simulation
│
▼
Integrated Decision Support

```

Each optimization module produces outputs that become inputs for downstream planning decisions, enabling coordinated optimization across the entire supply chain.

---

# Project Architecture

```

┌──────────────────────────────┐
│ Historical Retail Data │
└──────────────┬───────────────┘
│
▼
Demand Forecasting
(XGBoost • LightGBM • LSTM)
│
▼
Inventory Optimization
(EOQ • MILP)
│
▼
Supplier Evaluation
(AHP • TOPSIS • VIKOR • LightGBM • SHAP)
│
▼
Production Scheduling
(CP-SAT • PPO • Hybrid PPO+NEH)
│
▼
Vehicle Routing
(OR-Tools • ACO • PPO • Hybrid PPO+2-opt)
│
▼
Multi-Echelon RL Simulation
(PPO • A2C • DDPG • Curriculum PPO)
│
▼
Integrated Supply Chain Analytics

```

---

# Repository Overview

This repository consists of five integrated optimization phases.

| Phase | Module | Primary Objective |
|--------|---------|------------------|
| Phase 1 | Demand Forecasting & Inventory Optimization | Predict customer demand and optimize replenishment policies |
| Phase 2 | Vehicle Routing Optimization | Optimize delivery routes for capacitated vehicle routing problems |
| Phase 3 | Production Scheduling Optimization | Minimize production makespan using AI and optimization |
| Phase 4 | End-to-End RL Supply Chain Simulation | Learn intelligent replenishment policies through reinforcement learning |
| Phase 5 | Intelligent Supplier Selection | Optimize supplier portfolios using explainable AI and network analysis |

---

# Datasets

The framework combines multiple public benchmark datasets with realistic synthetic enterprise datasets.

| Phase | Dataset | Scale |
|--------|----------|------:|
| Demand Forecasting | Dunnhumby Retail Dataset | 2,912 Products |
| Vehicle Routing | CVRPLIB XML Benchmark | 10,000 Instances |
| Vehicle Routing with Time Windows | Homberger Benchmark | 60 Instances |
| Production Scheduling | JSPLIB | 162 Benchmark Instances |
| Reinforcement Learning | Synthetic Multi-Echelon Supply Chain | 4 Supply Chain Levels |
| Supplier Selection | Synthetic Enterprise Supplier Dataset | 500 Suppliers × 36 Months |

---

# Core Technologies

## Machine Learning

- XGBoost
- LightGBM
- Random Forest
- Gradient Boosting
- Ridge Regression
- Prophet
- ARIMA
- LSTM

---

## Reinforcement Learning

- PPO
- Curriculum PPO
- Multi-Agent PPO
- Transformer PPO
- A2C
- DDPG

---

## Optimization

- EOQ
- Mixed Integer Linear Programming
- Google OR-Tools
- CP-SAT
- Genetic Algorithm
- Tabu Search
- Ant Colony Optimization
- NSGA-II
- Pareto Optimization

---

## Explainable AI

- SHAP

---

## Decision Making

- AHP
- Fuzzy AHP
- TOPSIS
- Fuzzy TOPSIS
- VIKOR

---

## Network Science

- PageRank
- Betweenness Centrality
- Community Detection
- Network Resilience Analysis

---

# Project Pipeline

```

Retail Demand
↓
Demand Forecasting
↓
Inventory Optimization
↓
Supplier Evaluation
↓
Production Scheduling
↓
Vehicle Routing
↓
Supply Chain Simulation
↓
Performance Evaluation

```

---

# Research Contributions

This framework integrates multiple research areas into a unified supply chain optimization platform.

- Machine Learning for Demand Forecasting
- Inventory Optimization using Mathematical Programming
- Explainable AI-based Supplier Evaluation
- Reinforcement Learning for Multi-Echelon Inventory Control
- Hybrid Reinforcement Learning + Heuristic Optimization
- Network Science for Supplier Analysis
- Portfolio Optimization for Procurement
- Multi-Agent Reinforcement Learning
- Curriculum Learning
- Transformer-based Inventory Policies
- Dynamic Production Scheduling
- Supply Chain Disruption Simulation

---

# Framework Highlights

✅ End-to-End Supply Chain Optimization

✅ Machine Learning Forecasting

✅ Reinforcement Learning Control

✅ Explainable AI

✅ Operations Research

✅ Network Science

✅ Mathematical Optimization

✅ Hybrid AI + Optimization Algorithms

✅ Multi-Objective Optimization

✅ Enterprise-scale Simulation

---


---

# Phase 1 — Demand Forecasting & Inventory Optimization

## Objective

Predict future customer demand and optimize inventory replenishment using machine learning and mathematical optimization.

### Dataset

| Dataset | Scale |
|----------|------:|
| Dunnhumby Retail Dataset | 2,912 Products |
| Time Granularity | Daily & Weekly |
| Features | Product, Store, Price, Calendar Events |

---

## Methods Implemented

### Forecasting Models

- ARIMA
- Prophet
- LSTM
- XGBoost
- LightGBM

### Inventory Optimization

- Economic Order Quantity (EOQ)
- Mixed Integer Linear Programming (MILP)

---

## Best Forecasting Results

| Model | RMSE | Rank |
|--------|------|------|
| 🥇 XGBoost | **1.0743** | 1 |
| 🥈 LightGBM | 1.0894 | 2 |
| 🥉 LSTM | 4.0438 | 3 |
| Prophet | 4.2500 | 4 |
| ARIMA | 6.7461 | 5 |

### Statistical Validation

- Diebold-Mariano Test
- Bootstrapped Confidence Intervals
- Wilcoxon Signed Rank Test
- sMAPE Evaluation

---

## Inventory Optimization Results

| Method | Result |
|---------|--------|
| EOQ | Applied to 2,912 products |
| MILP | 50/50 Optimal Solutions |
| Solver | SciPy HiGHS |

### Key Finding

Tree-based machine learning models significantly outperform classical forecasting approaches while MILP produces leaner replenishment schedules than EOQ.

---

# Phase 2 — Vehicle Routing Optimization

## Objective

Optimize capacitated vehicle routing and time-window constrained transportation using optimization, metaheuristics, and reinforcement learning.

---

## Benchmark Datasets

- CVRPLIB XML Benchmark
- Homberger VRPTW Benchmark

---

## Methods Implemented

### Classical

- Greedy
- Greedy + 2-opt

### Exact Optimization

- Google OR-Tools

### Metaheuristics

- Genetic Algorithm
- Tabu Search
- Ant Colony Optimization

### Deep Learning

- Pointer Network

### Reinforcement Learning

- PPO

### Proposed Method

⭐ Hybrid PPO + 2-opt

---

## Benchmark Results

| Method | Average Distance |
|----------|----------------:|
| 🥇 Hybrid PPO + 2-opt | **27,780** |
| OR-Tools | 32,292 |
| Greedy + 2-opt | 34,494 |
| Greedy | 34,837 |
| Ant Colony Optimization | 35,193 |
| Tabu Search | 39,690 |
| Pointer Network | 41,512 |
| Genetic Algorithm | 49,144 |

---

## Key Findings

- Hybrid PPO + 2-opt improves routing quality by **16.2%** compared with OR-Tools.
- Nearly **39% improvement** over standalone PPO.
- Successfully combines reinforcement learning with local search refinement.

---

# Phase 3 — Production Scheduling Optimization

## Objective

Optimize job shop scheduling to minimize makespan while supporting dynamic scheduling and multi-objective optimization.

---

## Dataset

JSPLIB Benchmark

- 162 scheduling instances
- 6×6 to 100×20 problems

---

## Methods Implemented

### Heuristics

- FIFO
- SPT
- LPT
- NEH

### Exact Optimization

- OR-Tools CP-SAT

### Metaheuristics

- Genetic Algorithm
- Tabu Search

### Deep Reinforcement Learning

- PPO
- ⭐ Hybrid PPO + NEH

### Additional Research

- Dynamic Scheduling
- Graph Neural Networks
- NSGA-II
- Pareto Optimization

---

## Overall Benchmark

| Method | Avg Makespan |
|----------|------------:|
| 🥇 OR-Tools | **873** |
| 🥈 Hybrid PPO + NEH | 1,515 |
| PPO | 1,861 |
| Tabu Search | 3,518 |
| Genetic Algorithm | 3,536 |
| NEH | 3,589 |

---

## Key Findings

- Hybrid PPO + NEH achieves **16–22% improvement** over PPO.
- Approximately **28× faster** than OR-Tools.
- Supports real-time scheduling with competitive solution quality.

---

# Phase 4 — End-to-End Reinforcement Learning Supply Chain Simulation

## Objective

Learn optimal replenishment policies across a four-echelon supply chain under uncertain demand and disruptions.

---

## Supply Chain Structure

Supplier

↓

Warehouse

↓

Distributor

↓

Retailer

---

## Classical Policies

- Constant Order
- Demand Tracking
- EOQ
- Base Stock
- (s,S)

---

## Reinforcement Learning

- PPO
- A2C
- DDPG

---

## Advanced Reinforcement Learning

⭐ Curriculum PPO

⭐ Multi-Agent PPO

⭐ Transformer PPO

---

## Supply Chain Metrics

- Service Level
- Fill Rate
- Total Cost
- Holding Cost
- Backlog Cost
- Ordering Cost
- Bullwhip Effect

---

## Key Findings

- Curriculum PPO achieved the highest overall performance.
- Transformer PPO improved inter-echelon decision making.
- Multi-Agent PPO enabled decentralized optimization.
- Reinforcement learning consistently outperformed classical inventory policies.
- Learned policies demonstrated strong resilience under disruptions.

---

# Phase 5 — Intelligent Supplier Selection & Portfolio Optimization

## Objective

Develop an explainable AI framework for supplier ranking and optimal procurement portfolio selection.

---

## Enterprise Dataset

| Metric | Value |
|---------|-------|
| Suppliers | 500 |
| Historical Records | 36 Months |
| Features | 30+ |
| Supplier Types | 7 |

---

## Methods Implemented

### Feature Engineering

- Composite Supplier Scoring

### MCDM

- AHP
- Fuzzy AHP
- TOPSIS
- Fuzzy TOPSIS
- VIKOR

### Machine Learning

- Ridge Regression
- Random Forest
- Gradient Boosting
- XGBoost
- LightGBM

### Risk Analytics

- Binary Classification
- Multi-Class Classification
- Failure Prediction

### Network Science

- PageRank
- Betweenness Centrality
- Community Detection

### Portfolio Optimization

- Single Sourcing
- Dual Sourcing
- Triple Sourcing
- Pareto Frontier

### Explainable AI

- SHAP

---

## Machine Learning Results

| Model | CV R² |
|--------|------:|
| 🥇 LightGBM | **0.9640** |
| Gradient Boosting | 0.9452 |
| XGBoost | 0.9444 |
| Random Forest | 0.9323 |

---

## Risk Prediction

| Model | AUC |
|--------|----:|
| 🥇 Random Forest | **0.9999** |
| 🥇 LightGBM | **0.9999** |

---

## Key Findings

- LightGBM achieved the highest supplier ranking performance.
- SHAP identified delivery consistency and quality consistency as the most influential factors.
- Network science identified critical supplier bottlenecks.
- Portfolio optimization recommended optimal dual sourcing strategies with minimal procurement risk.

---

# Overall Benchmark Summary

| Phase | Best Method | Key Achievement |
|--------|-------------|----------------|
| Demand Forecasting | XGBoost | RMSE = **1.0743** |
| Inventory Optimization | MILP | 50/50 Optimal Solutions |
| Vehicle Routing | Hybrid PPO + 2-opt | **16.2%** better than OR-Tools |
| Production Scheduling | Hybrid PPO + NEH | **28× faster** than OR-Tools |
| RL Supply Chain | Curriculum PPO | Highest Service Level |
| Supplier Ranking | LightGBM | CV R² = **0.9640** |
| Supplier Risk | Random Forest / LightGBM | AUC = **0.9999** |

---


# Repository Structure

```text
AI-Supply-Chain-Optimization/
│
├── #1 Demand + Inventory/
│   ├── src/
│   ├── Dataset/
│   ├── results/
│   └── README.md
│
├── #2 Transportation/
│   ├── src/
│   ├── XML/
│   ├── results/
│   └── README.md
│
├── #3 Production Scheduling Optimization/
│   ├── src/
│   ├── Dataset/
│   ├── results/
│   └── README.md
│
├── #4 End-to-End RL Simulation/
│   ├── src/
│   ├── results/
│   └── README.md
│
├── #5 Supplier Selection/
│   ├── src/
│   ├── Dataset/
│   ├── results/
│   └── README.md
│
├── integrated_results/
├── supply_chain_integration.py
├── requirements.txt
└── README.md
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Supply-Chain-Optimization.git

cd AI-Supply-Chain-Optimization
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install all dependencies

```bash
pip install -r requirements.txt
```

---

# Running the Complete Framework

Execute the integrated pipeline

```bash
python supply_chain_integration.py
```

---

## Run Individual Phases

### Phase 1

```bash
cd "#1 Demand + Inventory"
```

Run forecasting and inventory optimization.

---

### Phase 2

```bash
cd "#2 Transportation"
```

Run vehicle routing optimization.

---

### Phase 3

```bash
cd "#3 Production Scheduling Optimization"
```

Run production scheduling benchmark.

---

### Phase 4

```bash
cd "#4 End-to-End RL Simulation"
```

Run reinforcement learning supply chain simulation.

---

### Phase 5

```bash
cd "#5 Supplier Selection"
```

Run supplier ranking and portfolio optimization.

---

# Results

The framework demonstrates the effectiveness of combining machine learning, reinforcement learning, and mathematical optimization across the entire supply chain.

### Major Results

- XGBoost achieved the highest forecasting accuracy with an RMSE of **1.0743**.
- MILP produced optimal inventory policies while reducing unnecessary inventory costs.
- Hybrid PPO + 2-opt reduced routing distance by **16.2%** compared with Google OR-Tools.
- Hybrid PPO + NEH improved production scheduling performance by **16–22%** over standalone PPO while executing **28× faster** than OR-Tools.
- Curriculum PPO produced the highest service levels and strongest disruption resilience in multi-echelon inventory control.
- LightGBM achieved the highest supplier ranking performance with a **CV R² of 0.9640**.
- Random Forest and LightGBM achieved **AUC = 0.9999** for supplier risk prediction.
- SHAP explainability identified On-Time Delivery Consistency and Quality Consistency as the most influential supplier selection criteria.
- Portfolio optimization successfully identified low-risk dual sourcing strategies balancing procurement cost and resilience.

---

# Novel Contributions

## 1. End-to-End Supply Chain Optimization

Unlike isolated optimization projects, this framework integrates forecasting, procurement, production, transportation, and operational decision-making into a single AI-driven pipeline.

---

## 2. Hybrid Reinforcement Learning Frameworks

Introduced two hybrid optimization strategies:

- Hybrid PPO + 2-opt for vehicle routing.
- Hybrid PPO + NEH for production scheduling.

These combine global reinforcement learning with local search heuristics for improved solution quality.

---

## 3. Explainable Procurement Analytics

Developed an explainable supplier evaluation framework combining:

- Machine Learning
- Multi-Criteria Decision Making
- SHAP Explainability
- Network Science
- Portfolio Optimization

---

## 4. Advanced Reinforcement Learning

Implemented modern reinforcement learning techniques including:

- Curriculum Learning
- Multi-Agent Reinforcement Learning
- Transformer-based PPO

for robust multi-echelon inventory optimization.

---

## 5. Enterprise Decision Support

The framework demonstrates how artificial intelligence can support coordinated decision-making across procurement, inventory management, production planning, logistics, and supply chain resilience.

---

# Technologies Used

## Programming

- Python

## Machine Learning

- Scikit-learn
- XGBoost
- LightGBM

## Deep Learning

- TensorFlow
- PyTorch

## Reinforcement Learning

- Stable-Baselines3
- Gymnasium

## Optimization

- Google OR-Tools
- SciPy
- PuLP

## Explainable AI

- SHAP

## Network Science

- NetworkX

## Data Analysis

- Pandas
- NumPy

## Visualization

- Matplotlib

---

# Future Work

The framework can be extended in several directions:

- Digital Twin-enabled supply chain optimization.
- Graph Neural Networks for supplier recommendation.
- Multi-objective reinforcement learning.
- Carbon-aware logistics optimization.
- Real ERP/SAP integration.
- Warehouse Management System (WMS) connectivity.
- Internet of Things (IoT)-enabled inventory tracking.
- Federated learning across distributed supply chains.
- Large Language Model (LLM)-assisted supply chain analytics.
- Real-time optimization using streaming operational data.

---

# Roadmap

- ✅ Phase 1 — Demand Forecasting & Inventory Optimization
- ✅ Phase 2 — Vehicle Routing Optimization
- ✅ Phase 3 — Production Scheduling Optimization
- ✅ Phase 4 — End-to-End Reinforcement Learning Supply Chain Simulation
- ✅ Phase 5 — Intelligent Supplier Selection & Portfolio Optimization
- ✅ Integrated End-to-End Supply Chain Pipeline

---

# Author

**Aklesh Mishra**

Graduate Student | Artificial Intelligence | Machine Learning | Operations Research | Supply Chain Analytics

---

# Acknowledgements

This project utilizes publicly available benchmark datasets and open-source software including:

- Dunnhumby Retail Dataset
- CVRPLIB
- Homberger VRPTW Benchmark
- JSPLIB
- Google OR-Tools
- Stable-Baselines3
- XGBoost
- LightGBM
- SHAP
- PyTorch
- TensorFlow

---

## ⭐ If you found this project useful, consider giving it a star!
