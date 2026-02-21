# 1 Qubit Representation
The core of a quantum computer is the qubit and its evolution. The state of a qubit can be represented generally with the following form.

<p align="center">
$\ket\psi = \alpha\ket0 + \beta\ket1$
</p>  

Where $\alpha$ and $\beta$ are complex numbers whose squared modulus equals 1.  

<p align="center">
$|\alpha|^2 + |\beta|^2 = 1, \quad \alpha, \beta \in \mathbb{C}$
</p>

## 1.1 State Vector

In the FPGA, the qubit's state can be represented by two arrays of 16-bit numbers with a depth of 2 to store the amplitudes. One state vector is dedicated to the real component, while the other state vector is dedicated to the imaginary component.

| Real State Vector |
|:---  |
| $\alpha_{re}$ [15:0]   |
| $\beta_{re}$ [15:0]    |

| Imaginary State Vector |
|:---  |
| $\alpha_{im}$ [15:0]   |
| $\beta_{im}$ [15:0]    |

While this notation is clean, simple, and can easily be extended to multiple qubits, it falls apart when dealing with entangled states. Since entangled states cannot be described without reference to its entangled partner, a more complicated state vector approach is required. The state vector is expanded to include all possible states of the system. Using the planned 3-qubit system, we have the following state vectors:

| Real State Vector |
|:---  |
| $\alpha_{000,re}$ [15:0] |
| $\alpha_{001,re}$ [15:0] |
| $\alpha_{010,re}$ [15:0] |
| $\alpha_{011,re}$ [15:0] |
| $\alpha_{100,re}$ [15:0] |
| $\alpha_{101,re}$ [15:0] |
| $\alpha_{110,re}$ [15:0] |
| $\alpha_{111,re}$ [15:0] |

| Imaginary State Vector |
|:---  |
| $\alpha_{000,im}$ [15:0] |
| $\alpha_{001,im}$ [15:0] |
| $\alpha_{010,im}$ [15:0] |
| $\alpha_{011,im}$ [15:0] |
| $\alpha_{100,im}$ [15:0] |
| $\alpha_{101,im}$ [15:0] |
| $\alpha_{110,im}$ [15:0] |
| $\alpha_{111,im}$ [15:0] |

Owing to the the normalization condition, state vector amplitudes are limited to -1 to +1. Signed fixed point notation can be used to represent the decimal component with increased accuracy, only having to sacrifice two bits for sign and integer compared to floating point.

|  b[15]   |    b[14]    |   b[13:0]    |
|  :---:   |  :------:   |   :-----:    |
| Sign Bit | Integer Bit | Decimal Bits |

This notation yields a range of -2 to 1.99993896484375 with a resolution of 6.1e-5

### 1.1.1 Conversion from Decimal to Fixed Point

Conversion to the listed fixed point notation is simple. Multiplication of the decimal value by $2^14 = 16384$ (the resolution of the fixed point notation) scales the number up. The resulting number is rounded down (leading to some accuracy loss) and converted to binary via standard methods.

For example, a frequently used number is $|\frac{1}{\sqrt2}|$ = 0.7071067812. Multiplied by $2^14$ results in 11585.2375. This is rounded down to an integer, 11585. In hex, this is 0x2D41. If this was a negative number, the integer would be -11585 and 0xD2BF

## 1.2 Qubit Initialization

The start of every simulation will begin with a reset, initializing the qubit to the $\ket0$ state, so $\alpha_{re}$ will be set to +1 (0x4000) while the remaining states are set to 0.

In the case of the QFT, the hardware is structured such that it has defined initialization states. These states will load into the first quantum vector after the reset condition is cleared. The hardware will read in values from two hex files which contain the input dataset the QFT will be applied on. One file will be dedicated to the real component and the other to the imaginary component. The entries in the files must in hexadecimal format, 16 bits wide, and $2^n$ deep.

## 1.3 Quantum State Vectors

The state vector structure detailed in section 1.1 will be used for qubits throughout the simulation. Each time a gate is applied to a qubit, its output will be placed into a new quantum state vector. Each quantum state vector is a group of flip flops, and on each clock edge, these flip flops are updated. This does come at the expense of slowed down operation, but is great from a debug perspective. Future improvements could remove these flip flops. The quantum state registers are structured such that any number of qubits can be specified at compile time, provided the logic can fit in the part. The quantum state vector also has a write enable, preventing the QSV from updating unless this is set high. Typically this is always pulled high in the implementation.