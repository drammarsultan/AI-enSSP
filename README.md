# AI-enSSP: superseded, do not use

> **This repository is superseded and kept only as a record.** Its code and results must not be used or cited.

## Why

The experiment scripts in this repository (`experiments/run_benchmarks.py`, `experiments/run_ablation.py`, `experiments/run_scalability.py`) do not run the technique or any baseline tool. They generate values around the means reported in the first version of PeerJ Computer Science submission cs-138901. The results of that version cannot be verified and have been withdrawn by the author.

## What replaced it

The study was re-executed in full, and the technique was redesigned and renamed **enSSP-SO**. It no longer contains the learned components (GNN, LSTM, Transformer, DQN) described here. Those were evaluated and did not outperform simple rules.

The code, Docker environment, raw results of every run and the scripts that reproduce every table of the revised paper are archived at Zenodo:

**https://doi.org/10.5281/zenodo.24603174**

The state-exploration tool used by enSSP-SO is enSSP-J: https://github.com/drammarsultan/enssp-j

## Contact

Ammar Sultan, Department of Software Engineering, Al-Balqa Applied University, Al-Salt, Jordan (ammar.sultan@bau.edu.jo)
