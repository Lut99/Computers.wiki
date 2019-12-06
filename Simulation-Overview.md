# Simulation Overview
The simulation part of the Computer project involves four major layers that work together:
1) The Hardware
2) Chaos Assembly (instruction sets)
3) GreeC-Language
4) Athena OS

These layers can be thought of as the same functionality as the four-layer network model. The first layer, the hardware, is the layer that facilitates basic computation, e.g. instruction-level, binary code. This includes the Computer, CPU, Memory and PCI components. This hardware directly supports the second layer. This is the basic code that is run in the simulation, and is defined in Instruction Sets. To allow easier programming in them, the Chaos Assembly Language compiles nearly 1-to-1 to such a set, which can then by run on Computers.

The third layer is more abstract, and is the GreeC Programming Language. This language compiles to Chaos Assembly or directly to the underlying instruction sets, and is vital for the development of more complex code. This code resembles C, which is partly to which is thanks it's name.

Finally, using GreeC and Chaos, the Athena OS is build. This is a simple OS on which programs can be run, completing the framework of the Simulation. Within this, setups with networking or otherwise interesting programs can be tested and ran.