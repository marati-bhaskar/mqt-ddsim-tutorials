# MQT DDSIM Tutorial Series

Welcome to the comprehensive MQT DDSIM tutorial series! These Jupyter notebooks will guide you from installation to advanced quantum circuit simulation using Decision Diagrams.

## 📚 Tutorial Overview

This series contains **12 progressive tutorials** designed for learners with **no prior quantum computing experience**. Each tutorial builds on the previous ones, covering all major features of MQT DDSIM.

## 🎯 Prerequisites

- Python 3.8 or higher
- Basic Python programming knowledge
- Jupyter Notebook or JupyterLab (or VS Code with Jupyter extension)

## 📖 Tutorial Sequence

### **Fundamentals** (Tutorials 0-2)

#### **00 - Introduction and Setup**
- What is MQT DDSIM and Decision Diagrams?
- Installation and verification
- Available backends overview
- Your first quantum circuit

#### **01 - Basic Circuit Simulation**
- QASM simulator basics
- Single-qubit gates (X, H, etc.)
- Multi-qubit gates (CNOT)
- Bell states and GHZ states
- Understanding measurement statistics

#### **02 - Statevector Simulation**
- Understanding quantum statevectors
- Amplitudes and probabilities
- Visualizing quantum states
- Single-qubit states: |0⟩, |1⟩, |+⟩

---

### **Building Blocks** (Tutorials 3-4)

#### **03 - Quantum Gates Exploration**
- Pauli gates (X, Y, Z)
- Rotation gates (RX, RY, RZ)
- Two-qubit gates (CNOT, CZ, SWAP)
- Three-qubit gates (Toffoli, Fredkin)
- Gate matrices and unitaries

#### **04 - Bell States and Entanglement**
- All four Bell states
- Quantum entanglement explained
- Quantum teleportation protocol
- Correlation measurements

---

### **Applications** (Tutorial 5)

#### **05 - Quantum Algorithms**
- **Deutsch-Jozsa Algorithm** - Constant vs balanced functions
- **Grover's Search Algorithm** - Quantum search speedup
- **Quantum Fourier Transform** - Foundation for many algorithms
- Complete implementations with explanations

---

### **Advanced Simulation** (Tutorials 6-9)

#### **06 - Noise Simulation**
- Realistic quantum noise models
- Depolarizing noise
- Amplitude damping (T1 relaxation)
- Stochastic vs deterministic noise simulation

#### **07 - Unitary Simulation**
- Computing circuit unitary matrices
- Verifying gate operations
- Circuit verification and debugging
- Unitarity checks

#### **08 - Path Simulation**
- Path simulation framework
- When to use path simulation
- Memory-efficient simulation
- Comparison with standard simulation

#### **09 - Hybrid Schrödinger-Feynman Simulation**
- Hybrid simulation approach
- Automatic method selection
- Best for large circuits
- Performance optimization

---

### **Integration & Best Practices** (Tutorials 10-11)

#### **10 - Qiskit Primitives**
- **Sampler Primitive** - Getting measurement outcomes
- **Estimator Primitive** - Computing expectation values
- Observable measurements
- Use cases for VQE and QAOA

#### **11 - Advanced Features and Best Practices**
- Understanding Decision Diagrams
- When DDs work best
- Performance optimization tips
- Simulator comparison
- Best practices summary

---

## 🚀 Getting Started

### 1. Set Up Your Environment

```bash
# Navigate to the tutorial directory
cd /home/rgbsm/quantum/mqt_demo

# Activate the virtual environment
source venv/bin/activate

# Verify installation
python -c "import mqt.ddsim; print(f'MQT DDSIM version: {mqt.ddsim.__version__}')"
```

### 2. Start Jupyter

**Option A: Jupyter Notebook**
```bash
jupyter notebook
```

**Option B: JupyterLab**
```bash
jupyter lab
```

**Option C: VS Code**
- Open VS Code in the `mqt_demo` directory
- Open any `.ipynb` file
- Select the **Python (mqt_demo)** kernel from the kernel selector

### 3. Select the Correct Kernel

**IMPORTANT**: Make sure to select the `Python (mqt_demo)` kernel for all notebooks!

- In Jupyter: Kernel → Change Kernel → Python (mqt_demo)
- In VS Code: Click the kernel selector (top right) → Select Python (mqt_demo)

---

## 📊 Recommended Learning Path

### **Beginner Path** (First Time Learners)
Complete tutorials in order: **00 → 01 → 02 → 03 → 04 → 05**

This covers all fundamentals and basic algorithms.

### **Intermediate Path** (Some Quantum Knowledge)
- Start with: **00, 01** (setup & basics)
- Skip to: **05** (algorithms)
- Then: **06, 07** (noise & unitaries)
- Finally: **10** (primitives)

### **Advanced Path** (Experienced Users)
- Quick review: **00** (setup)
- Focus on: **06-11** (advanced features)
- Deep dive: **08, 09** (path & hybrid simulation)

---

## 🎓 Learning Objectives

By completing all tutorials, you will be able to:

✅ Install and configure MQT DDSIM
✅ Create and simulate quantum circuits
✅ Understand quantum gates, states, and entanglement
✅ Implement quantum algorithms (Deutsch-Jozsa, Grover, QFT)
✅ Simulate noisy quantum circuits
✅ Use different simulation backends efficiently
✅ Integrate MQT DDSIM with Qiskit primitives
✅ Optimize quantum simulations for performance
✅ Debug and verify quantum circuits

---

## 🔗 Useful Resources

### Official Documentation
- **MQT DDSIM Docs**: https://mqt.readthedocs.io/projects/ddsim/
- **GitHub Repository**: https://github.com/munich-quantum-toolkit/ddsim
- **Qiskit Docs**: https://qiskit.org/documentation/

### MQT Ecosystem
- **MQT Core**: Core quantum functionality
- **MQT DDVis**: Decision Diagram Visualization
- **MQT QMAP**: Quantum Circuit Mapping
- **MQT Bench**: Quantum Circuit Benchmarks

### Research Papers
See the MQT DDSIM documentation for citations and research papers on Decision Diagram-based quantum simulation.

---

## 💡 Tips for Success

1. **Run all cells** - Don't just read, execute the code!
2. **Experiment** - Modify parameters, try different gates
3. **Visualize** - Use the plotting functions to understand results
4. **Compare** - Try different simulators on the same circuit
5. **Ask questions** - Check the documentation if something is unclear

---

## 🐛 Troubleshooting

### Common Issues

**Issue**: `ModuleNotFoundError: No module named 'mqt'`
- **Solution**: Make sure you're using the `Python (mqt_demo)` kernel

**Issue**: Plots not showing
- **Solution**: Run `%matplotlib inline` at the start of the notebook

**Issue**: Kernel crashes on large circuits
- **Solution**: Start with fewer qubits, gradually increase

**Issue**: Slow simulation
- **Solution**: Try different backends (path_simulator, hybrid_simulator)

---

## 📞 Getting Help

- **Documentation**: https://mqt.readthedocs.io/projects/ddsim/
- **GitHub Issues**: https://github.com/munich-quantum-toolkit/ddsim/issues
- **Discussions**: https://github.com/munich-quantum-toolkit/ddsim/discussions

---

## 🎉 Next Steps After Completion

After completing all tutorials, consider:

1. **Implement your own quantum algorithms**
2. **Explore MQT DDVis** for visualizing Decision Diagrams
3. **Contribute to MQT DDSIM** - it's open source!
4. **Read research papers** on Decision Diagram methods
5. **Try MQT QMAP** for quantum circuit mapping
6. **Join the MQT community** on GitHub

---

## 📝 Tutorial Files

```
00_Introduction_and_Setup.ipynb
01_Basic_Circuit_Simulation.ipynb
02_Statevector_Simulation.ipynb
03_Quantum_Gates_Exploration.ipynb
04_Bell_States_and_Entanglement.ipynb
05_Quantum_Algorithms.ipynb
06_Noise_Simulation.ipynb
07_Unitary_Simulation.ipynb
08_Path_Simulation.ipynb
09_Hybrid_Simulation.ipynb
10_Qiskit_Primitives.ipynb
11_Advanced_Features.ipynb
```

---

## 🙏 Acknowledgments

These tutorials are based on the [MQT DDSIM documentation](https://mqt.readthedocs.io/projects/ddsim/en/latest/), developed by the Munich Quantum Toolkit team at the Technical University of Munich.

---

## 📄 License

These tutorials are provided for educational purposes. MQT DDSIM is open-source software - check the [GitHub repository](https://github.com/munich-quantum-toolkit/ddsim) for license details.

---

**Happy Learning!** 🚀🔬⚛️

*Start with Tutorial 00 and enjoy your journey into quantum computing with MQT DDSIM!*





