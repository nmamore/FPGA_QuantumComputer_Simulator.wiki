# 5 To the Future

There are several opportunities for improvement in the project. The most readily apparent is updating the Verilog to be more modular. As it stands, anything other than 3 qubits will not work with the majority of the files. Making the Verilog modular such that a parameter can set the number of qubits makes using the FPGA most reasonable. Further, restructuring some of the code such that the implementations are not hardcoded would be better from a coding and professional standpoint.

Following in the same vein is allowing the FPGA to be setup via PC interaction. As of now, the data is set at compile time and then requires a button press to actually measure the data. Having a USB link where the computer can dictate the input sample to be computed and also control and retrieve the measurements would be ideal for a practical use case.

The last thing to come to mind is to perform benchmarking on physical hardware. This will serve as the true Litmus test.

As a first pass, I am very happy with the results I have so far!