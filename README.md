# Quantum Error Correction Research

Researcher: Gilbert Julius Silaen

Affiliation: Universitas Indonesia (UI)

Project Period: 2026

Version: 1.0

## Research Title

Symplectic Analysis of Single-Fault Propagation in Syndrome-Extraction Circuits for Quantum LDPC Codes

A Computational Investigation Using Stabilizer-Code Simulation

## Abstract

This project investigates the computational analysis of Pauli-error propagation in ancilla-based stabilizer syndrome-extraction circuits using binary symplectic methods.

The research develops a simulation framework for representing Pauli operators, constructing stabilizer codes, modeling CNOT-based syndrome-extraction circuits, and injecting single Pauli faults to study their effects on data qubits and measurement records.

The Steane [[7,1,3]] quantum error-correcting code is used as a validation prototype. The computational framework is intended to provide a foundation for further investigation of quantum low-density parity-check (QLDPC) codes.

## Research Objectives

1. Implement binary symplectic representations of Pauli operators.
2. Construct and validate stabilizer and CSS code structures.
3. Simulate Pauli propagation through CNOT-based circuits.
4. Investigate the effects of single-gate Pauli faults.
5. Analyze syndrome distinguishability and stabilizer equivalence.
6. Establish a computational framework that can be extended to quantum LDPC codes.

## Computational Framework

The project is organized into six computational stages:

1. Pauli Representation
2. Stabilizer and QLDPC Code Construction
3. Syndrome Extraction Circuit and Pauli Propagation
4. Circuit-Level Fault Injection
5. Syndrome and Correctability Analysis
6. Complete Stabilizer Extraction

The implementation uses Python and Jupyter Notebooks.

## Preliminary Results

The integrated Steane-code validation experiment produced the following results:

- CSS commutation checks passed.
- The ideal syndrome test passed.
- All 21 single-qubit Pauli tests passed.
- 24 CNOT gates were included in the modeled circuit.
- 360 two-qubit Pauli fault cases were evaluated.
- 312 cases were classified as detectable.
- 48 cases were classified as stabilizer-equivalent.
- No individual fault case was classified as a logical error.

Pairwise analysis identified 64 pairs of fault cases with identical sequential measurement records but non-stabilizer-equivalent final data errors.

These pairs are distinguishability witnesses within the modeled circuit. They are not independent logical failures, a logical error rate, or proof of full fault tolerance.

## Research Limitations

The current implementation has several limitations:

- Faults are modeled as Pauli errors injected after CNOT operations.
- State preparation, reset, and measurement are treated as ideal.
- A probabilistic noise model is not included.
- Repeated syndrome-extraction rounds and a complete decoder are not implemented.
- The completed validation experiment uses the Steane code. A complete BB-code/QLDPC circuit experiment remains future work.

No claim of research novelty or full fault tolerance is made.

## Repository Structure

The repository contains computational notebooks, research documentation, and supporting files.

## Reproducibility

The notebooks are designed to be executed in sequence using Python and Jupyter Notebook or Google Colab.

Notebooks 04 and 05 use serialized intermediate results. Notebook 04 should be executed before Notebook 05, and the generated data file must remain available at the path expected by Notebook 05.

## Research Documentation

The repository includes:

- Research Report
- Technical Documentation
- Six computational Jupyter Notebooks

## License

The source code in this repository is distributed under the MIT License.

---

Researcher: Gilbert Julius Silaen

Institution: Universitas Indonesia
