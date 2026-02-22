# 2 Quantum Gates
Evolution of a qubit are mathematically represented by a matrix multiplication on the qubit's state vectors. These matrices are referred to as gates, due to the similarity to classical gates in digital logic. The size of each matrix is determined by the number of qubits operated on. For a single qubit, a 2x2 matrix is needed, 2 qubits needs a 4x4, 3 needs 8x8, etc. Matrix multiplication is represented as follows and generalizes for larger matrices.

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

## 2.2 Gates for the QFT

### 2.3.1 The Hadamard Gate

The Hadamard is one of the most used gates. It takes an input state vector and generates a superposition. A single qubit structure is as follows:

$$
H \ket{\psi} = \frac{1}{\sqrt{2}}\begin{bmatrix}
1 & 1 \\
1 & -1
\end{bmatrix}
\begin{bmatrix}
\alpha \\
\beta
\end{bmatrix} = 
\begin{bmatrix}
\alpha + \beta \\
\alpha - \beta
\end{bmatrix}
$$

While the implementation is combinatoral and executes at once (not accounting for propagation delay) the gate can be thought of in a few steps. The first step is determined at runtime- the bitmask. The value of the bitmask determines what qubits the Hadamard gate is applied on. For the 3 qubit system we have:

| Bitmask | Gates Applied (q2q1q0) |
|---------|------------------|
| 0 (000) | III              |
| 1 (001) | IIH              |
| 2 (010) | IHI              |
| 3 (011) | IHH              |
| 4 (100) | HII              |
| 5 (101) | HIH              |
| 6 (110) | HHI              |
| 7 (111) | HHH              |

The next step is addition or subtraction of the state vector. Depending on the Hadamard gates applied, amplitudes will be summed to generate the new amplitudes. These summations are hard-coded into the FPGA. The QFT only applies single qubit Hadamard gates, but the code can support any combination. For the single qubit variants, the same general pattern is followed. The output at a specific index will be the input state vector at that index +/- the input state vector at that index + $2^n$ where n is the bit position of the Hadamard gate. The summation will be positive for the first index associated with the pair and negative for the second summation associated with the pair.

Following this is multiplication by the scalar factor of $\frac{1}{\sqrt{2^n}}$ where n is the number of Hadamard gates applied. In the QFT, it is simply $\frac{1}{\sqrt{2}}$ (0x2D41). The result of this step is stored in a temporary 32-bit register and arithmetically shifted to the right by 14. This reduces the number back to the 16-bit data used in the datapath. An arithmetic shift is required to preserve the sign of the amplitude.

Finally the result is passed to the output. This maps the 32-bit temporary result to the 16-bit output. Since the arithmetic shift is performed at this point, there is no loss of data from truncating the bit width provided the lower 16-bits are preserved.

### 2.3.1 The Controlled Rotation Gate

The rotation gate multiplies the input state vector by a phase factor. These rotations are controlled by a qubit and performed on the target qubit. The control qubit must be 1 for the rotation to take effect. When the control is 1, the rotation is applied on the "1" state of the target qubit. The "0" state is left alone. In implementation, the gate is an identity on all state vector inputs except for those where the control and target are both "1." These gates are interesting in that they are the only ones in the simulator that require mixing the imaginary state vector and real state vector. The phase of the rotation is determined by the type of gate. For a simple 3-qubit system, this only required $\frac{\pi}{2}$ and $\frac{\pi}{4}$.

Rotation gates are also interesting in that they are symmetrical about the control and target. If we flipped the control and target, we would see no difference in output state. The general matrix for the controlled rotation is the following:

$$
CROT = \begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & e^{i\varphi}
\end{bmatrix}
$$

The control and target is specified by the compile time parameters CONTROL and TARGET. Setting these values equal to the bit position (0 for q0, 1 for q1, etc) determines which qubit is target and which is control. With three qubits there are only 6 combinations and 3 unique outputs. Any output other than those that yield these combinations are invalid and will yield an identity operation.

#### 2.3.1.1 Rotation by $\frac{\pi}{2}$

A rotation by $\frac{\pi}{2}$ is mathematically equivalent to multiplying by i. This means that the input real component will become imaginary, and the input imaginary component will become imaginary and negated ($i^2$ = -1). The code maps the real state vector to the imaginary and the imaginary state vector to the real (along with a negation) instead of doing any multiplication. This prevents any loss of accuracy with this operation.

#### 2.3.1.2 Rotation by $\frac{\pi}{4}$


A rotation by $\frac{\pi}{4}$ is mathematically equivalent to multiplying by $\frac{1}{\sqrt2}(1+1i)$. This is a more involved operation than the $\frac{\pi}{2}$ rotation. The real output will now be the input real state - the input imaginary state and the imaginary output state will be the real input state + the imaginary input state. Both of these results will be multiplied by $\frac{1}{\sqrt2}$.

### 2.3.2 The Swap Gate

The swap gate exchanges the states of two selected qubits. As with the controlled gates, there are only 3 unique options for a 3 qubit system. Depending on the selection at compile time for SWAP (0 to swap 0 and 1, 1 to swap 0 and 2, 2 to swap 1 and 2, identity otherwise) the states are mapped from one qubit to the other. No multiplication is required, introducing no error.