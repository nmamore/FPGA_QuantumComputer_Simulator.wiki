# 3 Measuring the State Vector

After the state vector has gone through its various state evolution, the quantum computer measures the state to collapse it to a classical result. There is a single result for every measurement and its value is determined probabilistically. Each state's probability of being measured is given by:

<p align="center">
$P = \bar{\alpha} * \alpha = (\alpha_{re})^2 + (\alpha_{im})^2$
</p>

## 3.1 Generating Probabilities

Implementation of the probabilities changes the structure of the last few states. Since the probabilities are purely real, there is no more need for an imaginary state vector after this step. The probability is stored within its own state vector which takes the same form as the real or imaginary state vector, but there is only the one.

The math for this is straightforward. For each index, the probability is the real input at that index squared + the imaginary input at that index squared. As with other multiplications this result is temporarily stored in a 32-bit register and arithmetically shifted to the right 14 places. At this point, it is technically not required to arithmetically shift or even continue to use a sign bit as no negative component is possible. However, in the interest of keeping the same general structure, it will be treated as though the value could be negative.

As mentioned, the result of this computation is stored in a new state vector.

## 3.2 Cumulative Distribution Function

These probabilities are used to generate a cumulative distribution function. Each index is set to the probability of that index plus the probability of the previous index. This sums across all probabilities with the final index being equal to 1. The creation of these windows provides a range for a random number to fall into. States with high probabilities have a large window, while those with low probabilities have a small window.

Similar to the individual probabilities, the cumulative distribution is stored in its own state vector.

## 3.3 Measurement

A measurement is performed by taking a random number input and comparing it against the windows. If the random number falls within the window of a particular state, that state is determined to be the measured value and will be the result. The comparison is done via multiple if statements which are checked every clock cycle. At this point our state vector is no longer necessary, and the result is stored in a single register of $2^n$. This is the classical result.

This block of code will not execute unless an external signal is set high. This signal tells the FPGA to perform the measurement. Since the FPGA operates quickly, this ensures a person or computer can actually see the result of a measurement.

## 3.3.1 Random Number Generation

The generation of a random number is done via a linear feedback shift register. This starts with a specific seed value (arbitrarily set to 0x4123) and shifts this result one bit to the left every clock cycle. The most significant bit is dropped off and the least significant bit is the XOR of bit 4, 13, and 15. This XOR is considered the "tap" and the bit positions are selected to maximize the amount of possible random numbers that can be generated.

This is not truly random. It can be predicted by knowing the initial seed and the number of clock cycles that have passed since its initialization. For the purposes of the simulator this is random enough. Owing to the data structure, the two most significant bits are set to 0 prior to being input to the measurement module. This ensures the RNG lines up with the result it is being compared against perfectly.
