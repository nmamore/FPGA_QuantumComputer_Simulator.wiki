# 2 Quantum Gates
Evolution of a qubit are mathematically represented by a matrix multiplication on the qubit's state vectors. These matrices are referred to as gates, owing the similarity to classical gates in digital logic. The size of each matrix is determined by the number of qubits operated on. For a single qubit, a 2x2 matrix is needed, 2 qubits needs a 4x4, 3 needs 8x8, etc. Matrix multiplication is represented as follows and generalizes for larger matrices.

# 2.1 Quantum Gate Form

$$
M \ket{\psi} = \begin{bmatrix}
a & b \\
c & d
\end{bmatrix}
\begin{bmatrix}
\alpha \\
\beta
\end{bmatrix} = 
\begin{bmatrix}
(a*\alpha) + (b*\beta) \\
(c*\alpha) + (d*\beta)
\end{bmatrix}
$$

Multiplication is implemented on the FPGA in lower-level building blocks and is recognized in code simply by "*". Generally, this operation is carried out through AND gates, add, and shift operations. A temporary register is dedicated to holding the 32-bit product produced by the operation. The result is arithmetically shifted 14-bits to the right to convert back to a 16-bit number. Multiplication is resource intensive and slow, so if possible, multiplication is avoided by leveraging certain properties of gates.

## 2.2 Basic Gates

### 2.2.1 The X Gate

The most basic example of a gate. It inverts the coefficients of the input state vector.

$$
X \ket{\psi} = \begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
\begin{bmatrix}
\alpha \\
\beta
\end{bmatrix} = 
\begin{bmatrix}
\beta \\
\alpha
\end{bmatrix}
$$

Here the coefficients can simply be exchanged via a simple register exchange. No slow multiplication required and no error is introduced.
