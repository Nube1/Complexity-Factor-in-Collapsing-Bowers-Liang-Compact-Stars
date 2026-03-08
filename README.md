# Complexity Factor in Collapsing Bowers–Liang Compact Stars

### Numerical Companion to the Paper  
**“Impact of Pressure Anisotropy on Static and Dynamical Complexity in Collapsing Compact Stars”**

**Authors**  
R. R. M. Mahomane  
M. Govender  
S. D. Maharaj  
K. P. Reddy  

**Affiliation**  
Durban University of Technology (DUT)  
University of KwaZulu-Natal (UKZN)

---

## Overview

This repository provides the **numerical verification and visualization tools** supporting the analytical results presented in the paper.

The project investigates how **pressure anisotropy influences gravitational complexity** during the collapse of relativistic compact stars using the **Bowers–Liang anisotropic sphere** as the seed configuration.

The notebook reproduces the key theoretical results by computing and visualizing the **complexity factor \(Y_{TF}\)**, analyzing **anisotropic stresses**, and simulating **dynamical evolution during dissipative collapse**.

---

## Scientific Background

In relativistic self-gravitating systems, the **complexity factor** measures the deviation from the simplest fluid configuration.

For a spherically symmetric anisotropic fluid, the complexity factor is

\[
Y_{TF} = 4\pi \Pi + \mathcal{E}
\]

where:

- \( \Pi = P_t - P_r \) is the **pressure anisotropy**  
- \( \mathcal{E} \) is the **electric part of the Weyl tensor**

The **Bowers–Liang model** provides an exact solution describing a **constant density anisotropic sphere**, making it an ideal baseline configuration for studying gravitational complexity.

This repository numerically explores how the **anisotropy parameter \(h\)** affects the complexity structure of compact stars.

---

## Repository Contents


Complexity-Bowers-Liang/
│
├── notebooks/
│ └── complexity_bowers_liang.ipynb
│
├── src/
│ ├── bowers_liang.py
│ ├── complexity_factor.py
│ ├── tolman_mass.py
│ └── collapse_simulation.py
│
├── figures/
│ └── plots generated from simulations
│
├── requirements.txt
│
└── README.md


---

## Numerical Demonstrations

### 1. Bowers–Liang Pressure Profile

The radial pressure profile \(P_r(r)\) is computed for a **constant density configuration** \(\rho = \rho_0\) with anisotropy parameter \(h\).  

Increasing \(h\):

- Enhances anisotropy  
- Modifies the internal pressure distribution  
- Alters the gravitational complexity

---

### 2. Pressure Anisotropy

The anisotropy function \(\Pi = P_t - P_r\) is calculated and plotted across the stellar interior.  

This reveals how anisotropic stresses influence the **internal gravitational structure**.

---

### 3. Static Complexity Factor

The complexity factor \(Y_{TF}\) is evaluated for different values of \(h\).  

Plots demonstrate how anisotropy drives deviations from the **minimal complexity configuration**.

---

### 4. Conformal Flatness Verification

The Bowers–Liang solution is **conformally flat**, i.e., \(\mathcal{E} = 0\).  

The notebook verifies this numerically by computing the **electric Weyl scalar**, confirming that the **initial seed configuration has zero Weyl curvature**.

---

### 5. Dynamical Evolution During Collapse

The notebook simulates the **time evolution of the complexity factor** during dissipative collapse, including:

- Heat flux  
- Time-dependent metric functions  
- Anisotropic stresses  

This tracks how \(Y_{TF}(t,r)\) evolves as the system departs from equilibrium.

---

### 6. Stability Analysis

The code verifies the **stability condition**:

\[
\frac{dP_r}{dr} < 0
\]

ensuring that the radial pressure decreases outward—necessary for a **physically acceptable compact star**.

---

### 7. Tolman Mass Decomposition

The **Tolman mass** \(m_T(r)\) is computed and decomposed to show contributions from:

- Density  
- Radial pressure  
- Tangential pressure  
- Anisotropy  

This highlights the relationship between the Tolman mass and **gravitational complexity**.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/complexity-bowers-liang.git
cd complexity-bowers-liang

Install dependencies:

pip install -r requirements.txt
Requirements

numpy

scipy

matplotlib

sympy

jupyter

Running the Notebook

Start Jupyter:

jupyter notebook

Open:

notebooks/complexity_bowers_liang.ipynb

Run all cells to reproduce the numerical results.

Reproducibility

All simulations are designed to reproduce the theoretical results from the accompanying paper, providing:

Transparent numerical verification

Reproducible figures

Open scientific workflow

Citation

If you use this repository in your research, please cite:

Mahomane, R. R. M., Govender, M., Maharaj, S. D., & Reddy, K. P.
Impact of Pressure Anisotropy on Static and Dynamical Complexity in Collapsing Compact Stars.

License

MIT License

Acknowledgements

This work was conducted through collaboration between:

Durban University of Technology

University of KwaZulu-Natal

with support from the Relativistic Astrophysics and Gravitation research community.# Complexity-Factor-in-Collapsing-Bowers-Liang-Compact-Stars
