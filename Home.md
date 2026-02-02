# Mathematical Foundations of Quantum Computing

This page outlines the core mathematical principles utilized in the **Quantum-Algorithm-Lab**. Understanding these concepts is essential for analyzing how quantum circuits manipulate information differently than classical bits.

---

## 1. The Qubit and State Vector Representation

Unlike a classical bit which is either $0$ or $1$, a quantum bit (qubit) exists in a linear combination of states, known as **Superposition**. A qubit's state $|\psi\rangle$ is represented as a vector in a two-dimensional Hilbert space:

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$$

Where $\alpha, \beta \in \mathbb{C}$ are probability amplitudes, satisfying the normalization condition:
$$|\alpha|^2 + |\beta|^2 = 1$$



---

## 2. Quantum Logic Gates and Unitary Operators

Quantum gates are mathematically represented by **Unitary Matrices**. A matrix $U$ is unitary if its conjugate transpose $U^\dagger$ is also its inverse: $U^\dagger U = I$. This ensures that quantum evolution is reversible and preserves probability.

### Core Gates implemented in this Lab:

* **Hadamard (H):** Creates superposition by mapping basis states to $|+\rangle$ and $|-\rangle$.
    $$H = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$$
* **Pauli-X (NOT):** Flips the state of a qubit (Classical NOT gate equivalent).
    $$X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$$
* **CNOT (Controlled-NOT):** The fundamental gate for creating **Entanglement** between two qubits. It flips the target qubit if and only if the control qubit is $|1\rangle$.



---

## 3. Grover’s Algorithm: Amplitude Amplification

Grover’s algorithm provides a quadratic speedup for unstructured search. It operates by rotating the state vector towards the "target" state through two main operators:

1.  **The Oracle ($U_\omega$):** Inverts the phase of the target state $|w\rangle$.
2.  **The Diffusion Operator ($D$):** Reflects the amplitudes about the average state.

The iterative application of the Grover Operator $G = D U_\omega$ increases the probability amplitude of the target state while suppressing others.



---

## 4. Quantum Fourier Transform (QFT)

The QFT is the quantum analogue of the Discrete Fourier Transform. It is the powerhouse behind **Shor’s Factoring Algorithm**. Mathematically, it performs the following transformation on the state $|j\rangle$:

$$QFT_N |j\rangle = \frac{1}{\sqrt{N}} \sum_{k=0}^{N-1} e^{2\pi i jk / N} |k\rangle$$

In circuit terms, this is implemented using a series of Hadamard gates and controlled phase-rotation gates ($R_k$), showcasing the efficiency of quantum parallelism in period-finding problems.

---

### Key Takeaway for Engineers
In this project, we transition from **Boolean Algebra** (Classical) to **Linear Algebra over Complex Numbers** (Quantum). Every visual result in the Streamlit dashboard is a measurement of these vector rotations in Hilbert space.