# Quantum Combinatorial Designs

This repository contains Python implementations, Jupyter notebooks (`.ipynb`), and verification tools for quantum combinatorial designs, with a particular focus on **Mutually Unbiased Bases (MUBs)** and **Quantum Latin Squares (QLS)**. 

This repository is structured to be simple, self-contained, and easy for examiners and researchers to explore.

---

## Repository Structure

The code is organized progressively from basic concepts and visualization tools to core mathematical constructions and real-world quantum hardware applications:

1. **`qdesigns/`**: The core Python helper library containing algorithms for Galois fields, MUB construction (Wootters-Fields methods for primes and prime powers), QLS generation, verification certificates, and visualization.
2. **`1_basics_and_visualization.ipynb`**: Interactive notebook demonstrating MUB inner products, block matrix overlap plots, and basic design visualizations.
3. **`2_classical_latin_squares.ipynb`**: Introduction to classical Latin squares.
4. **`3_mub_constructions.ipynb`**: Demonstrations of Wootters-Fields MUB constructions in prime and prime-power dimensions, alongside symbolic verification.
5. **`4_qls_constructions.ipynb`**: Methods for constructing Quantum Latin Squares, proving orthogonality (OQLS), and verification algorithms.
6. **`5_approximate_mub_d6/`**: Workflows and reproducibility scripts for unanchored approximate MUB optimization in dimension 6 (corresponding to submitted paper/software releases).
7. **`6_applications_hardware.ipynb`**: Real quantum hardware implementations (Qiskit), QPU benchmarks, and active error mitigation strategies on QLS.

---

## Setup & Running the Notebooks

To ensure the notebooks run cleanly and import the helper engine `qdesigns` from any directory without path manipulation:

1. **Clone the repository**:
   ```bash
   git clone git@github.com:fatahjamro/quantum-combinatorial-designs.git
   cd quantum-combinatorial-designs
   ```

2. **Install the dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Install the `qdesigns` package in editable mode**:
   ```bash
   pip install -e .
   ```
   *Note: This allows any script or notebook in this repository to use `import qdesigns` directly.*

4. **Launch Jupyter / Marimo**:
   ```bash
   jupyter lab
   ```

---

## License

This project is licensed under the Apache License 2.0. See the `LICENSE` file for details.
