4. Results

To actually make sure this all works, we have to test it! We have create in FPGA the following circuit:

<img width="1037" height="168" alt="image" src="https://github.com/user-attachments/assets/19a06a51-4136-4400-b406-773b86cc4313" />

and are executing the circuit on these values:

| $\ket{\psi_0}$ |
|:---  |
| 000:  0.350 + 0.020j ( 5734 + 327j) |
| 001: -0.320 + 0.000j (-5243 +   0j) |
| 010:  0.370 - 0.020j ( 6062 - 328j) |
| 011: -0.350 + 0.040j (-5735 + 655j) |
| 100:  0.300 - 0.020j ( 4915 - 328j) |
| 101: -0.340 + 0.000j (-5571 +   0j) |
| 110:  0.370 - 0.040j ( 6062 - 656j) |
| 111: -0.410 + 0.000j (-6718 +   0j) |


<img width="680" height="300" alt="image" src="https://github.com/user-attachments/assets/90215828-ce33-4523-bcd5-ee80d47e8a57" />


This input state is already normalized, and comes from "Quantum Computing: An Applied Approach Second Edition" by Jack Hidary. We will use this section to show how the state vector evolves and compare it against the simulation of the verilog code. The state vector at each step will display the real and imaginary amplitude together via decimal (what you would get if you did the calculation out by hand) and via integer (what the FPGA is calculating). A screenshot of the FPGA simulation at each point will be included.

We can see this general structure in $\phi_0$ where the 000 state corresponds to its integer representation in the screenshot. sv_re is the real component of the state vector and sv_im is the imaginary component of the state vector.

The data in this vector alternates positive and negative (ignore imaginary, real dominates) every other bit or 2/8 = 1/4. We return to a positive number 4 times within the dataset. So the result of our Fourier transform ideally would be 4.

## 4.1 Operations on Q2

### 4.1.1 Hadamard

The first state is a Hadamard on q2 which expands the state vector as a superposition of q2. We can expect to see that every $2^2 = 4$ states will be added together with the second iteration being subtracted (000 = 000 + 100; 100 = 000 - 100, etc.).

| $\ket{\psi_1}$ |
|:---  |
| 000:  0.460 + 0.000j ( 7529 -   1j) |
| 001: -0.467 + 0.000j (-7647 +   0j) |
| 010:  0.523 - 0.042j ( 8572 - 696j) |
| 011: -0.537 + 0.028j (-8806 + 463j) |
| 100:  0.035 + 0.028j (  579 + 463j) |
| 101:  0.014 + 0.000j (  231 +   0j) |
| 110:  0.000 - 0.014j (    0 + 231j) |
| 111:  0.042 + 0.028j (  695 + 463j) |

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/446017f5-288f-4c71-9e56-3758e2297b41" />

### 4.1.2 Q1 Controlled Rotation by $\frac{\pi}{2}$

The rotation on q2 will map the negation of the imaginary input to the real output and the real input to the imaginary output. This only impacts states where q2 and q1 are both "1" which is 110 and 111. The remaining states are unaffected.

| $\ket{\psi_2}$ |
|:---  |
| 000:  0.460 + 0.000j ( 7529 -   1j) |
| 001: -0.467 + 0.000j (-7647 +   0j) |
| 010:  0.523 - 0.042j ( 8572 - 696j) |
| 011: -0.537 + 0.028j (-8806 + 463j) |
| 100:  0.035 + 0.028j (  579 + 463j) |
| 101:  0.014 + 0.000j (  231 +   0j) |
| 110: -0.014 + 0.000j (- 231 +   0j) |
| 111: -0.028 + 0.042j (- 463 + 695j) |

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/263940c9-462d-4f49-a97d-32d5650a4b17" />

### 4.1.3 Q0 Controlled Rotation by $\frac{\pi}{4}$

The rotation on q2 will map the sum of the negation of the imaginary input and the real input to the real output and the sum of the real input and imaginary input to the imaginary output. This only impacts states where q2 and q0 are both "1" which is 101 and 111. The remaining states are unaffected.

| $\ket{\psi_3}$ |
|:---  |
| 000:  0.460 + 0.000j ( 7529 -   1j) |
| 001: -0.467 + 0.000j (-7647 +   0j) |
| 010:  0.523 - 0.042j ( 8572 - 696j) |
| 011: -0.537 + 0.028j (-8806 + 463j) |
| 100:  0.035 + 0.028j (  579 + 463j) |
| 101:  0.010 + 0.010j (  163 + 163j) |
| 110: -0.014 + 0.000j (- 231 +   0j) |
| 111: -0.050 + 0.010j (- 819 + 164j) |

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/fc773a04-fa56-481d-b151-4fd1d9c7a57d" />

## 4.2 Operations on Q1

### 4.2.1 Hadamard

The Hadamard on q1 expands the state vector as a superposition of q1. We can expect to see that every $2^1 = 2$ states will be added together with the second iteration being subtracted (000 = 000 + 010; 010 = 000 - 010, etc.).

| $\ket{\psi_4}$ |
|:---  |
| 000:  0.695 - 0.030j ( 11384 - 493j) |
| 001: -0.710 + 0.020j (-11634 + 327j) |
| 010: -0.045 + 0.030j (-  738 + 491j) |
| 011:  0.050 - 0.020j (   819 - 328j) |
| 100:  0.015 + 0.020j (   246 + 327j) |
| 101: -0.028 + 0.014j (-  464 + 231j) |
| 110:  0.035 + 0.002j (   572 + 327j) |
| 111:  0.042 + 0.000j (   694 -   1j) |

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/064201ff-8e09-43f7-9c12-7d1ab3d80f78" />

### 4.2.2 Q0 Controlled Rotation by $\frac{\pi}{2}$

The rotation on q1 will map the negation of the imaginary input to the real output and the real input to the imaginary output. This only impacts states where q1 and q0 are both "1" which is 011 and 111. The remaining states are unaffected.

| $\ket{\psi_5}$ |
|:---  |
| 000:  0.695 - 0.030j ( 11384 - 493j) |
| 001: -0.710 + 0.020j (-11634 + 327j) |
| 010: -0.045 + 0.030j (-  738 + 491j) |
| 011:  0.020 + 0.050j (   328 + 819j) |
| 100:  0.015 + 0.020j (   246 + 327j) |
| 101: -0.028 + 0.014j (-  464 + 231j) |
| 110:  0.035 + 0.002j (   572 + 327j) |
| 111:  0.000 + 0.042j (     1 + 694j) |

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/38406ca5-22ca-4a32-ae17-843519beb72d" />

## 4.3 Operations on Q0

### 4.3.1 Hadamard

The Hadamard on q0 expands the state vector as a superposition of q0. We can expect to see that every $2^0 = 1$ states will be added together with the second iteration being subtracted (000 = 000 + 001; 001 = 000 - 001, etc.).

| $\ket{\psi_6}$ |
|:---  |
| 000: -0.011 - 0.007j (-  177 - 118j) |
| 001:  0.993 - 0.035j ( 16275 - 580j) |
| 010: -0.018 + 0.057j (-  290 + 926j) |
| 011: -0.046 - 0.014j (-  754 - 232j) |
| 100: -0.009 + 0.024j (-  155 + 394j) |
| 101:  0.031 + 0.004j (   502 +  67j) |
| 110:  0.025 + 0.044j (   405 + 721j) |
| 111:  0.025 - 0.016j (   403 - 260j) |

<img width="700" height="520" alt="image" src="https://github.com/user-attachments/assets/0dbb936f-b0ca-4a39-90ae-a505b15ec87d" />

## 4.4 Swap of Q2 and Q0

To reflect standard Fourier transform convention, the q2 and q0 state vectors are swapped.

| $\ket{\psi_7}$ |
|:---  |
| 000: -0.011 - 0.007j (-  177 - 118j) |
| 001:  0.009 + 0.024j (-  155 + 394j) |
| 010: -0.018 + 0.057j (-  290 + 926j) |
| 011:  0.025 + 0.044j (   405 + 721j) |
| 100:  0.993 - 0.035j ( 16275 - 580j) |
| 101:  0.031 + 0.004j (   502 +  67j) |
| 110: -0.046 - 0.014j (-  754 - 232j) |
| 111:  0.025 - 0.016j (   403 - 260j) |

<img width="700" height="546" alt="image" src="https://github.com/user-attachments/assets/b61c903f-fbe8-461a-8bdc-750802c07f68" />

## 4.5 Measurement

## 4.5.1 Probability

Here we calculate the probability by squaring the real and imaginary parts of each index and summing them.

| $P(\ket{\psi_7})$ |
|:---  |
| 000: 0.000 (    2) |
| 001: 0.001 (   10) |
| 010: 0.004 (   57) |
| 011: 0.003 (   41) |
| 100: 0.998 (16187) |
| 101: 0.001 (   15) |
| 110: 0.002 (   37) |
| 111: 0.001 (   14) |

<img width="700" height="429" alt="image" src="https://github.com/user-attachments/assets/ed350c16-7dab-45aa-9d06-a9055fab288e" />

## 4.5.2 Probability Windows

Each index of probability is summed to generate a cumulative distribtion function for comparison against a random number.

| $CDF(\ket{\psi_7})$ |
|:---  |
| 000: 0.000 (    2) |
| 001: 0.001 (   12) |
| 010: 0.004 (   69) |
| 011: 0.007 (  110) |
| 100: 0.995 (16297) |
| 101: 0.996 (16312) |
| 110: 0.998 (16349) |
| 111: 0.999 (16363) |

<img width="700" height="446" alt="image" src="https://github.com/user-attachments/assets/9250a894-15fc-45d9-bb13-b3f792e737ba" />

## 4.5.3 Classical Result

There is not much math here to discuss. Based on our probabilities, we will get a result that is "4" meow 98% of the time.

<img width="1129" height="513" alt="image" src="https://github.com/user-attachments/assets/3b0f425d-c932-4199-9a4b-6f7db39bdaab" />

We can see in the sim that the majority of our classical results are 4.

## 4.6 Benchmark

Of course part of the interest in FPGA is how much of a speed up can it offer. Looking at the simulation of the FPGA, it would take 10 clock cycles before data was available at the output. With a 50MHz clock (not atypical for FPGAs) this is 200ns.

<img width="1031" height="504" alt="image" src="https://github.com/user-attachments/assets/715c3925-d7c0-40ba-8463-23967a1e2868" />

A qiskit sim using the same algorithm and datasets yields ~1ms time for a single shot.

<img width="1274" height="617" alt="image" src="https://github.com/user-attachments/assets/cc70696f-c950-4711-9f54-16b31f7df44f" />

While this should be confirmed on physical hardware, there is strong evidence that FPGA offers a substantial speedup in simulating!

## 4.7 Hardware

We can see via the images below the circuitry running on FPGA. We see the state immediately after reset (0) and after a measurement is initiated (4) which is our expected value.

![IMG_3234](https://github.com/user-attachments/assets/81e4dc24-db93-4c14-ac64-56b949d3b771)

After Reset

![IMG_3235](https://github.com/user-attachments/assets/e8278fd5-d6c6-4efb-8995-5124beb668a4)
After Measurement