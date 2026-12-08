## 1. What is Qiskit

- Qiskit is not a simple simulator
- Qiskit helps us build, compile, and execute the quantum circuit

| What                   | How                                     |
| ---------------------- | --------------------------------------- |
| Qiskit SDK             | Bulld quantum circuit                  |
| Qiskit Circuit Library | Library provide gates and circuits      |
| Qiskit Transpiler      | Compile and optimize quantum circuit   |
| Qiskit Quantum Info    | Desmonstrate state, operator, fidelity |
| Qiskit Aer             | Quantum circuit on classic computer     |
| Qiskit IBM Runtime     | UI and complier on quantum system IBM  |
| NVIDIA cuQuantum       | Library speedup on GPU                 |

- The most 2 important parts are Qiskit Transpiler and Qiskit Aer

## 2. How Qiskit works

**i)** Quantum algorithm → Quantum circuit (Python SDK) → Qiskit Transpiler (Gate optimization)

**ii)** Transpiled circuit → Qiskit Aer → simulation on CPUs or GPUs. Aer can use OpenMP for CPU threads, CUDA for NVIDIA GPUs, and MPI to distribute a simulation across multiple processes on one or more nodes.

> This ii) is the main part we are currently focus on researching right now

**iii)** Transpiled Circuit → IBM Runtime

In this study, we focus on two levels of optimization:

- **Compiler-level optimization:** The Qiskit transpiler rewrites the circuit while preserving its intended behavior. For example, it can remove redundant gates, simplify gate sequences, and map qubits to a target device to reduce the number of SWAP gates needed.
- **Simulator-level optimization:** Qiskit Aer can speed up statevector simulation through gate fusion and cache blocking. Gate fusion combines several gates into one operation so the simulator can update the statevector in fewer passes. Cache blocking groups operations on the same block of data to reduce data movement between blocks and, in distributed runs, communication between processes.

A full statevector stores 2^n complex amplitudes for n qubits. Distributing it across multiple processes can reduce the amount of statevector data stored by each process, but the total number of amplitudes remains 2^n.

> Is it true if circuit A has 6 gates, circuit B has 67 gates, running A faster than B?

## 3) Making a quantum circuit

Simple example about using Qiskit SDK (Python) to build a quantum circuit

```Python
from qiskit import QuantumCircuit

qc = QuantumCircuit(3)

qc.h(0)
qc.cx(0, 1)
qc.cx(1, 2)
```

```text
q0 ──H────┬──────────
          │
q1 ───────+────┬─────
               │
q2 ────────────+─────
```

```text
QuantumCircuit
├── Qubits
├── Classical bits
├── Registers
├── Global phase
├── Parameters
└── Circuit instructions
    ├── H  (q0)
    ├── CX (q0, q1)
    └── CX (q1, q2)
```

## 4. DAGCircuit

DAG stands for Directed Acyclic Graph. Meaning no cycle in the graph

To optimize a circuit, Qiskit use this flow:

**QuantumCircuit → DAGCircuit → QuantumCircuit**

For example:

```Python
qc.h(0)
qc.x(1)
qc.cx(0, 1)
qc.z(1)
```

```mermaid
flowchart LR
    a["Input q0"] --> h["H"] --> cx["CX"] --> out["output q0"]
    b["Input q1"] --> x["X"] --> cx --> z["Z"]
```

By looking at this DAG, Qiskit can see which gates in depend on which gates, which gate's positions is fixed, which gates can be deleted or transformed into shorted circuit

```Python
from qiskit.converters import circuit_to_dag

# Convert a circuit into DAG
dag = circuit_to_dag(qc)

print(dag.depth())

for node in dag.topological_op_nodes():
    print(node.name, node.qargs)
```

This is Intermediate Representation (IR) of Qiskit. Qiskit uses PassManager to apply a series of analysis and transformation on this IR.

### Note: What is IR?

IR is the way the compiler answer these questions "Which gates must run first?", "Which gates can be executed parallelly?" The code `dag = circuit_to_dag(qc)` help converting the circuit into DAG. The optimizing step is NOT happening here, it will happen later base on this graph.
