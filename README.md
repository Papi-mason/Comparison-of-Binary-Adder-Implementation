# Comparison of Binary Adder Implementation in Quantum Computers

Author: Masahiro Waguri  
Date: July 5, 2022

##  Project Overview

This project investigates and compares the implementation of binary adders on quantum computers. The primary objective is to analyze different quantum adder circuits and evaluate their performance based on the number of **CNOT (CX) gates** required, which directly affects execution time and error rates.

### Purpose

To identify which quantum adder architecture (e.g., 4-qubit, 5-qubit, or 10-qubit full adders) performs best under different **qubit connectivity topologies**, such as:
- All-to-All
- IBM Almaden (20 qubits)
- Linear (10 qubits)
- Lattice (10 qubits)

## Background

### What is an Adder?

An **adder circuit** computes the sum of two binary inputs. In classical computation:
- **Half Adders** use XOR and AND gates.
- **Full Adders** extend this with an OR gate to handle a third input (carry-in).

### Quantum Adder Basics

Quantum adders are built with:
- **CX (CNOT)** gates: Quantum equivalent of XOR
- **Toffoli (CCX)** gates: Reversible gates used to control carry propagation

### Quantum Circuits Designed
1. **4-qubit Adder**  
2. **5-qubit Adder**  
3. **10-qubit Adder**

Each circuit uses qubits |0⟩ and |1⟩ instead of classical bits, with sum and carry-out qubits stored separately.

## Methodology

### 1. Circuit Construction
Quantum adders were designed using basic quantum logic gates.

### 2. Transpilation
Circuits were **transpiled** to optimize their gate count for different hardware topologies. Transpilation maps circuits onto physical hardware constraints, minimizing gates and errors.

### 3. Topology Considerations
Qubit connectivity influences whether a CNOT gate can be directly applied. If two qubits are not connected, a longer CNOT chain must be used.

### 4. CX Gate Comparison
Each adder’s CX gate count was measured after transpilation on different topologies.

## Results

| Circuit          | All-to-All | Almaden (20q) | Linear (10q) | Lattice (10q) |
|------------------|-------------|----------------|----------------|----------------|
| 4-bit Adder      | 11          | 191            | 183            | 176            |
| 5-bit Adder      | 21          | 183            | 192            | 163            |
| 10-bit Adder     | 58          | 223            | 233            | 165            |

> 🔎 Observation:  
Even though All-to-All topology theoretically allows for the fewest gates, real hardware constraints (like IBM's Almaden or lattice structures) affect the gate count after transpilation. The Lattice topology consistently showed fewer gates compared to others, especially in the 10-qubit circuit.

## References

1. Robert S. Sutor, *Dancing with Qubits*, Nov. 2019  
2. International Journal of Theoretical Physics, 59(12):1–17, December 2020  
   [Quantum Full Adder Circuit Model on ResearchGate](https://www.researchgate.net/figure/Circuit-model-of-a-quantum-full-adder_fig1_346508632)

## Acknowledgments

Special thanks to **Rum** and **Whit3z** for their guidance and support.  
I started this journey without any background in quantum computing. This project helped me understand quantum logic and its real-world applications.  
To my amazing seniors and friends—you made this semester truly memorable.

---  
Masahiro 
