The core of a quantum computer is the qubit and its evolution. The state of a qubit can be represented generally with the following form.  

<p align="center">
$\bra\psi = \alpha\bra0 + \beta\bra1$
</p>  

Where $\alpha$ and $\beta$ are complex numbers whose modulus equals 1.  

<p align="center">
$|\alpha|^2 + |\beta|^2 = 1, \quad \alpha, \beta \in \mathbb{C}$
</p>

In the FPGA, the qubit's state can be represented by an array of 18-bit numbers with a depth of 4 to store both the real and imaginary parts of each amplitude.  

| State Vector |
|:---  |
| $\alpha_{re}$ [17:0]   |
| $\alpha_{im}$ [17:0]   |
| $\beta_{re}$ [17:0]    |
| $\beta_{im}$ [17:0]    |

These numbers should have to be represented by floating point numbers. However, owing to the the normalization condition, the amplitudes are limited to -1 to +1. Fixed point notation will instead be used.  

|  b[17]   |    b[16]    |   b[15:0]    |
|  :---:   |  :------:   |   :-----:    |
| Sign Bit | Integer Bit | Decimal Bits |

The start of every simulation will initialize the qubit to the $\bra0$ state, so $\alpha_{re}$ will be set to +1 (0x10000) while the remaining states are set to 0.

This general structure will be used for qubits throughout the simulation. Each time a gate is applied to a qubit, its output will be placed into a new quantum state vector. Each quantum state vector is a group of flip flops, and on each clock edge, these flip flops are updated.