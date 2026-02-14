# 1 Qubit Representation
The core of a quantum computer is the qubit and its evolution. The state of a qubit can be represented generally with the following form.  

<p align="center">
$\ket\psi = \alpha\ket0 + \beta\ket1$
</p>  

Where $\alpha$ and $\beta$ are complex numbers whose squared modulus equals 1.  

<p align="center">
$|\alpha|^2 + |\beta|^2 = 1, \quad \alpha, \beta \in \mathbb{C}$
</p>

## 1.1 Representing Amplitudes

In the FPGA, the qubit's state can be represented by an array of 16-bit numbers with a depth of 4 to store both the real and imaginary parts of each amplitude.  

| State Vector |
|:---  |
| $\alpha_{re}$ [15:0]   |
| $\alpha_{im}$ [15:0]   |
| $\beta_{re}$ [15:0]    |
| $\beta_{im}$ [15:0]    |

These numbers should have to be represented by floating point numbers. However, owing to the the normalization condition, the amplitudes are limited to -1 to +1. Fixed point notation will instead be used.

|  b[15]   |    b[14]    |   b[13:0]    |
|  :---:   |  :------:   |   :-----:    |
| Sign Bit | Integer Bit | Decimal Bits |

This notation yields a range of -2 to ~1.9999 with a resolution of 6.1e-5

### 1.1.1 Conversion from Decimal to Fixed Point

The most significant bit (MSb) is the sign bit. The sign bit will hold a value of 0 for positive numbers and 1 for negative numbers. The 15th bit is the integer bit. Owing the normalization condition, only a single bit is needed as the largest (smallest) number we could have for an amplitude is +1 (-1). The remaining 14 bits are the decimal bits. Each bit placement is a negative power of 2, so the 14th bit is $2^{-1}$ and the 1st bit is $2^{-14}$.

Converting a decimal number to this notation is best explained via example. Let's use a frequently seen number like $\frac{1}{\sqrt2}$ = 0.7071067812

#### 1.1.1.1 Step 1

If the number is greater than or equal to 1, set the integer bit to 1. In our example, the integer bit will be 0. The sign bit will be revisited in a later step. For now, it will be 0 regardless of sign.

Binary = 00xx xxxx xxxx xxxx

#### 1.1.1.2 Step 2

Subtract $2^{-1}$ from the decimal. If the resulting number is positive, set the bit position of $2^{-1}$ to a 1. If the resulting number is negative, set the bit position to a 0. In our case 0.7071067812 - ($2^{-1}$ = 0.5) does yield a positive number of 0.2071067812, so we set a 1.

Binary = 001x xxxx xxxx xxxx

#### 1.1.1.3 Step 3

Since in the previous step we were able to subtract $2{^-1}$, we now use 0.2071067812 as our decimal. The next bit of $2{^-2}$ = 0.25 will yield a negative number if we subtract. So we set a 0 here.

Binary = 0010 xxxx xxxx xxxx

Now we move to the next bit. We are still using 0.2071067812 as our decimal since we were unable to subtract in the previous step. This process iterates until a 0 is calculated at which point we set the bit that yielded a zero to 1 and set any remaining bits to 0. Alternatively, we continue down this path until we run out of bits. This will result in a loss of accuracy.

Final Binary = 0010 1101 0100 0001

We can convert this back to decimal by adding the bit positions where we have a 1: (2^-14) + (2^-8) + (2^-6) + (2^-4) + (2^-3) + (2^-1) = 0.7070922852, approximately 0.000015 off from the actual number. 

#### 1.1.1.4 Step 4

Had this been a negative number, we would have started the same way. To convert to a negative number, we need to flip all of the bits and add 1.

Inverted Binary = 1101 0010 1011 1110
Inverted Binary + 1 = 1101 0010 1011 1111

## 1.2 Qubit Initialization

The start of every simulation will initialize the qubit to the $\ket0$ state, so $\alpha_{re}$ will be set to +1 (0x4000) while the remaining states are set to 0.

This general structure will be used for qubits throughout the simulation. Each time a gate is applied to a qubit, its output will be placed into a new quantum state vector. Each quantum state vector is a group of flip flops, and on each clock edge, these flip flops are updated.

## 1.3 Multiple Qubits

Simulation of single qubit is not terribly interesting. As a first pass, this project will simulate a 3 qubit system, but this logic can expand to any number of qubits provided those Qubits do not entangle. Again, not terribly interesting. In order to emulate an interesting quantum circuit, we expand on 1.1 to the following:

| State Vector |
|:---  |
| $\000_{re}$ [15:0] |
| $\000_{im}$ [15:0] |
| $\001_{re}$ [15:0] |
| $\001_{im}$ [15:0] |
| $\010_{re}$ [15:0] |
| $\010_{im}$ [15:0] |
| $\011_{re}$ [15:0] |
| $\011_{im}$ [15:0] |
| $\100_{re}$ [15:0] |
| $\100_{im}$ [15:0] |
| $\101_{re}$ [15:0] |
| $\101_{im}$ [15:0] |
| $\110_{re}$ [15:0] |
| $\110_{im}$ [15:0] |
| $\111_{re}$ [15:0] |
| $\111_{im}$ [15:0] |