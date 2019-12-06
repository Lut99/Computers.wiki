The first layer in the Simulation model is the hardware. This layer executes instructions in a simulated environment, but also makes sure that multiple computers can run concurrently, efficiently. To achieve this, the layer has been split up in three sections:

## Hardware Emulation
Hardware Emulation deals with all the Hardware within the simulation. This includes code for the CPU, Memory and various PCI devices. This means that most of this is noticable in the simulation, as this defines the execution speed and how much memory is available, for instance.

## User Input
User Input, is a bit more real-world. It creates the interface that is used to deal with the computers. This can be both a command-line interface, as even a screen that the hardware can draw on. It should be noted that all Computers share a single User Input engine, which means that none of them has _direct_ control over it.

## World Structure
World Structure is a complex but vital part of the simulation. It deals with three major things:
- Simulated Networking: provides the simulation in between computers for networking
- Hardware Virtualization: lets the hardware run concurrently as if it were real hardware
- Computer Distribution: distributes the computer to as many threads as possible, and even to other computers, to let them run as concurrent as possible.

Most of these are much more invisible when working in the simulation, but are very noticable if they don't. See their respective Wiki pages to learn more about each of these subjects.