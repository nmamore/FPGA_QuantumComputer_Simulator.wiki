Evolution of a qubit are mathematically represented by a matrix multiplication on the qubit's state vectors. These matrices are referred to as gates, owing the similarity to classical gates in digital logic. The size of each matrix is determined by the number of qubits operated on. For a single qubit, a 2x2 matrix is needed, 2 qubits needs a 4x4, 3 needs 8x8, etc. Matrix multiplication is represented as follows and generalizes for larger matrices.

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
