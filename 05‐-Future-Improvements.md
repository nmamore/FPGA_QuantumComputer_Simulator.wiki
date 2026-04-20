# 5 To the Future

There are several opportunities for improvement in the project. The most readily apparent is updating the Verilog to be more modular. As it stands, anything other than 3 qubits will not work with the majority of the files. Making the Verilog modular such that a parameter can set the number of qubits makes using the FPGA most reasonable. Further, restructuring some of the code such that the implementations are not hardcoded would be better from a coding and professional standpoint. It is also necessary to do so to use this implementation as a foundation for future work in FPGA simulation.

I would also be interested in implementing error modeling and correction to better match our current state of NISQ. Lastly, I would also be interested in implementing some amplitude encoding scheme rather than initializing the values directly.

As a first pass, I am very happy with the results I have so far!