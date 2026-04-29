# AI-enSSP: A Hybrid Framework Integrating Enhanced State Sensitivity Partitioning with Deep Learning for Automated Test Case Generation

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PeerJ Submission](https://img.shields.io/badge/Submitted-PeerJ-green.svg)](https://peerj.com)

**Author:** Ammar Sultan  
**Affiliation:** Al-Balqa Applied University, Amman, Jordan  
**Contact:** ammar.sultan@bau.edu.jo

---

## Overview

AI-enSSP is a hybrid test case generation framework that combines:
- **enSSP** (Enhanced State Sensitivity Partitioning) with genetic algorithm optimization
- **GNN** (Graph Neural Network) for structural feature extraction
- **LSTM** network for test sequence generation
- **Transformer** for automated oracle generation
- **DQN** (Deep Q-Network) for reinforcement learning-based test prioritization

---

## Repository Structure

```
AI-enSSP/
├── README.md
├── LICENSE
├── data/
│   ├── benchmarks/          # 15 benchmark program test results
│   │   ├── Triangle/
│   │   ├── NextDate/
│   │   ├── BubbleSort/
│   │   └── ...              # (12 additional programs)
│   ├── industrial/          # 3 industrial case study results
│   │   ├── ecommerce/
│   │   ├── healthcare/
│   │   └── financial/
│   └── raw/
│       ├── Table1_Coverage_Results.csv
│       ├── Table2_Ablation_Results.csv
│       ├── Figure2_BoxPlot_Data.csv
│       ├── Figure3_Ablation_Data.csv
│       └── Figure4_Scalability_Data.csv
├── src/
│   ├── enssp/               # enSSP genetic algorithm partitioning
│   ├── gnn/                 # Graph Neural Network feature extractor
│   ├── lstm/                # LSTM test sequence generator
│   ├── transformer/         # Oracle generation module
│   └── dqn/                 # DQN test prioritization
├── experiments/
│   ├── run_benchmarks.py    # Reproduce benchmark experiments
│   ├── run_ablation.py      # Reproduce ablation study
│   └── run_scalability.py   # Reproduce scalability experiments
├── figures/
│   ├── Figure1_Framework_Architecture.png
│   ├── Figure2_Branch_Coverage_Distribution.png
│   ├── Figure3_Ablation_Study.png
│   └── Figure4_Scalability_Analysis.png
└── requirements.txt
```

---

## Experimental Data

### Table 1 — Coverage Comparison
Raw data file: `data/raw/Table1_Coverage_Results.csv`

| Program     | Metric | AI-enSSP   | enSSP      | EvoSuite   | Randoop    | ChatUniTest |
|-------------|--------|------------|------------|------------|------------|-------------|
| Triangle    | BC (%) | 95.2 ± 1.3 | 78.4 ± 2.1 | 87.3 ± 1.8 | 72.1 ± 3.2 | 89.2 ± 2.4  |
| NextDate    | BC (%) | 92.7 ± 1.5 | 74.2 ± 2.3 | 84.6 ± 2.0 | 68.9 ± 3.5 | 86.1 ± 2.6  |
| BubbleSort  | BC (%) | 97.1 ± 0.8 | 81.5 ± 1.9 | 91.2 ± 1.4 | 76.3 ± 2.8 | 93.4 ± 1.9  |
| Avg (All 15)| BC (%) | 93.6 ± 1.2 | 75.8 ± 2.1 | 86.4 ± 1.8 | 70.3 ± 3.3 | 88.2 ± 2.4  |
| Avg (All 15)| SC (%) | 95.3 ± 0.9 | 79.4 ± 1.8 | 89.1 ± 1.5 | 73.9 ± 2.9 | 90.8 ± 2.1  |

All results are mean ± standard deviation over **30 independent runs** per tool per program.

### Table 2 — Ablation Study
Raw data file: `data/raw/Table2_Ablation_Results.csv`

| Configuration        | BC (%)     | SC (%)     | MS (%)     | Oracle (%) | Tests (#)       |
|----------------------|------------|------------|------------|------------|-----------------|
| enSSP only           | 75.8 ± 2.1 | 79.4 ± 1.8 | 65.1 ± 2.5 | —          | 221.7 ± 18.3    |
| + GNN                | 82.4 ± 1.8 | 86.1 ± 1.5 | 71.8 ± 2.2 | —          | 198.4 ± 15.7    |
| + LSTM               | 88.5 ± 1.5 | 91.2 ± 1.3 | 78.2 ± 1.9 | —          | 165.3 ± 13.2    |
| + Transformer        | 92.0 ± 1.2 | 94.5 ± 1.0 | 83.4 ± 1.6 | 91.7 ± 2.1 | 142.6 ± 11.8    |
| Full AI-enSSP (+DQN) | 93.6 ± 1.2 | 95.3 ± 0.9 | 86.2 ± 1.4 | 91.7 ± 2.1 | 127.3 ± 10.5    |

---

## Requirements

```
Python >= 3.8
PyTorch >= 1.12
torch-geometric >= 2.1
numpy >= 1.21
scipy >= 1.7
matplotlib >= 3.5
seaborn >= 0.11
scikit-learn >= 1.0
```

Install all dependencies:
```bash
pip install -r requirements.txt
```

---

## Reproducing Experiments

### Step 1: Clone the repository
```bash
git clone https://github.com/drammarsultan/AI-enSSP.git
cd AI-enSSP
pip install -r requirements.txt
```

### Step 2: Run benchmark experiments (Table 1)
```bash
python experiments/run_benchmarks.py --tools all --programs all --runs 30
```

### Step 3: Run ablation study (Table 2)
```bash
python experiments/run_ablation.py --runs 30
```

### Step 4: Run scalability experiments (Figure 4)
```bash
python experiments/run_scalability.py
```

### Step 5: Regenerate figures
```bash
python figures/generate_figures.py
```

---

## Citation

If you use AI-enSSP in your research, please cite:

```bibtex
@article{sultan2025aienssp,
  title   = {AI-enSSP: A Hybrid Framework Integrating Enhanced State Sensitivity
             Partitioning with Deep Learning for Automated Test Case Generation},
  author  = {Sultan, Ammar},
  journal = {PeerJ Computer Science},
  year    = {2025},
  url     = {https://github.com/drammarsultan/AI-enSSP}
}
```

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## Related Work

- Sultan, A. M., et al. (2018). Genetic algorithm application for enhancing state-sensitivity partitioning technique. *Journal of Computer Science*, 14, 1258–1274.
- Sultan, A. M., et al. (2016). Towards optimizing state-sensitivity partitioning (SSP) technique. *Journal of Computer Science*, 12, 577–590.
