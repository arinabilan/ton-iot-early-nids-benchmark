# Unsupervised Early Network Intrusion Detection on TON_IoT

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)]([https://www.python.org/](https://www.python.org/))
[![ML Paradigm](https://img.shields.io/badge/ML-Unsupervised%20One--Class-brightgreen.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Cybersecurity%20%26%20IoT%20NIDS-red.svg)]()
[![Research Paper](https://img.shields.io/badge/IEEE%20Paper-zero--day--early--ids-00629B.svg)](https://github.com/arinabilan/zero-day-early-ids)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

> **Companion Research Manuscript:** Full theoretical framework, mathematical formulation, and systematic literature synthesis are available in [`arinabilan/zero-day-early-ids`](https://github.com/arinabilan/zero-day-early-ids).

---

## Overview

Conventional flow-based Network Intrusion Detection Systems (NIDS) introduce a structural detection delay by waiting for session termination (`TCP FIN/RST`) or inactivity timeouts before issuing an alert. In fast-propagating IoT and network attacks, malicious payloads are often delivered before flow export completes.

This repository provides a **reproducible, leakage-free experimental pipeline** evaluating **unsupervised one-class anomaly detection** (trained exclusively on benign traffic) across **early packet micro-windows** ($N \in \{1, 3, 5, 10, 20\}$) versus **complete network flows** on the `TON_IoT` dataset.

---

## Pipeline Architecture & Engineering Highlights

1. **Raw PCAP Packet-Prefix Dissection (`dpkt`):**
   * Reconstructs bidirectional flows using canonical 5-tuples (`src_ip`, `dst_ip`, `src_port`, `dst_port`, `protocol`) directly from raw `.pcap` captures.
   * Extracts strictly causal features from the first $N$ packets ($N \in \{1, 3, 5, 10, 20\}$) without future-information leakage, plus stratified deterministic class balancing across 9 attack categories.
2. **Quantitative Data-Leakage Auditing:**
   * Automated profiling across 44 flow attributes to strip quasi-identifiers (`IPs`, `ports`), high-cardinality metadata (`dns_query`, `http_uri`), class-asymmetric fields ($\Delta > 20\text{ pp}$), and post-flow Zeek analyzer flags (`weird_*`, `missed_bytes`).
3. **Benign-Isolated Training & Calibration:**
   * Stratified 70/15/15 split where training and validation sets contain **only benign traffic**, ensuring zero exposure to attack signatures during model fitting, `MinMaxScaler` calibration, or threshold selection.
   * Operational threshold $\tau$ fixed at the 95th percentile ($Q_{95}$) of benign validation scores to enforce a nominal $\sim 5\%$ False Positive Rate (FPR).
4. **Bayesian Hyperparameter Optimization (`Optuna` TPE):**
   * Automated tuning of **Isolation Forest** (`n_estimators`, `max_samples`) and symmetric bottleneck **Deep Autoencoders** (`latent_dim`, `learning_rate`, `dropout`, `activation` with early stopping).
5. **Anti-Leakage Sanity Checks:**
   * **Permutation Importance:** AUPRC drop ranking across test features.
   * **Feature Ablation:** Minimal 4-feature baseline check to rule out hidden structural shortcuts.
   * **Uniform Random Noise Test ($U(0,1)$):** Confirms metric collapse to class prevalence when signal is removed.

---

## Repository Structure

    .
    ├── notebooks/
    │   ├── 01_full_flow_baseline.ipynb              # Full-flow baseline, leakage audit, Optuna tuning & sanity checks
    │   └── 02_pcap_prefix_early_detection.ipynb     # Raw PCAP parser (dpkt) & N in {1, 3, 5, 10, 20} evaluation
    ├── requirements.txt                             # Reproducible Python dependencies
    ├── LICENSE                                      # MIT License
    └── README.md                                    # Project documentation

---

## Benchmark Results (`TON_IoT` Raw PCAP Streams)

Evaluated at the benign-calibrated operational threshold ($Q_{95}$):

| Model / Window | MCC | F1-Macro | AUPRC | ROC-AUC | FPR | Inference Latency (ms/sample) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Isolation Forest ($N = 1$)** | **0.7080** | **0.8365** | 0.9938 | 0.9712 | 0.0337 | 0.0088 |
| Isolation Forest ($N = 3$) | 0.3170 | 0.5052 | 0.9922 | 0.9751 | 0.0168 | **0.0050** |
| Isolation Forest ($N = 5$) | 0.2211 | 0.3821 | 0.9925 | 0.9724 | 0.0144 | 0.0074 |
| Isolation Forest ($N = 10$) | 0.3344 | 0.5233 | **0.9949** | **0.9774** | 0.0144 | 0.0103 |
| Isolation Forest ($N = 20$) | 0.3239 | 0.5115 | 0.9937 | 0.9675 | 0.0144 | 0.0102 |
| Isolation Forest (Full Flow) | 0.1085 | 0.2163 | 0.9913 | 0.9638 | **0.0096** | 0.0112 |
| **Autoencoder ($N = 1$)** | **0.5546** | **0.7308** | 0.9678 | 0.7973 | 0.0385 | 0.0332 |
| Autoencoder ($N = 3$) | 0.4873 | 0.6702 | 0.9885 | 0.9523 | 0.0144 | 0.0328 |
| Autoencoder ($N = 5$) | 0.2898 | 0.4715 | 0.9853 | 0.9283 | 0.0144 | **0.0320** |
| Autoencoder ($N = 10$) | 0.2725 | 0.4501 | **0.9928** | **0.9695** | 0.0144 | **0.0320** |
| Autoencoder ($N = 20$) | 0.2380 | 0.4030 | 0.9716 | 0.8255 | 0.0120 | 0.0335 |
| Autoencoder (Full Flow) | 0.0903 | 0.1896 | 0.9916 | 0.9629 | **0.0072** | 0.0326 |

### Key Takeaways
* **First-Packet Discriminative Power:** Isolation Forest on $N = 1$ achieves $\text{MCC} = 0.7080$ and $\text{AUPRC} = 0.9938$ with **0.0088 ms/sample** inference latency, confirming strong early-stage anomaly signatures in initial packet headers and handshakes.
* **Full-Flow Dilution Effect:** Aggregating entire sessions degrades threshold-dependent operational classification ($\text{MCC} \approx 0.09\text{--}0.11$) due to score overlap near $Q_{95}$, even when global ranking metrics ($\text{AUPRC} > 0.99$) remain high.

---

## Setup & Execution

1. **Clone the repository and install dependencies:**

       git clone [https://github.com/arinabilan/ton-iot-early-nids-benchmark.git](https://github.com/arinabilan/ton-iot-early-nids-benchmark.git)
       cd ton-iot-early-nids-benchmark
       pip install -r requirements.txt

2. **Prepare the `TON_IoT` dataset:**
   * Place `train_test_network.csv` inside `./data/` to run `notebooks/01_full_flow_baseline.ipynb`.
   * Place raw `.pcap` captures (`normal_pcaps/` and `normal_attack_pcaps/`) inside `./data/Network_dataset_pcaps/` to run `notebooks/02_pcap_prefix_early_detection.ipynb`.

---

## Author

**Arina Bilan**  
Department of Informatics Engineering — Universidad de Santiago de Chile (USACH)  
Santiago, Chile · `arina.bilan@usach.cl`