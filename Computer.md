The Computer-class is the very basic part of a simulated computer. Below is described how it should work.

## 1. Component Overview
The computer is in charge of all components, and should therefore provide access between them. It holds references to all stored components - that is, the CPU, Memory (RAM), Hard Drive and associated PCI devices - and passes itself as reference to the CPU, so that instruction can access any of these. This functionality is simple, but vital.

## 2. Hardware Concurrency
For now, each instruction is only able to access memory or hard disks and should then sleep until the required result is achieved. This means that they perform _blocking_ operations to any component, which simplifies the implementation a lot. To facilitate this, the Computer class has three functions that can be called upon:
