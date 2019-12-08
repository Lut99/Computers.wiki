The Computer-class is the very basic part of a simulated computer. Below is described how it should work.

## 1. Component Overview
The computer is in charge of all components, and should therefore provide access between them. It holds references to all stored components - that is, the CPU, Memory (RAM), Hard Drive and associated PCI devices - and passes itself as reference to the CPU, so that instruction can access any of these. This functionality is simple, but vital.

## 2. Hardware Concurrency
For now, each instruction is only able to access memory or hard disks and should then sleep until the required result is achieved. This means that they perform _blocking_ operations to any component, which simplifies the implementation a lot. To do this, all hardware components extend the ```HardwareComponent``` class, which the Computer stores in the Component list. Then, it has a function that can be called from a separate thread that processes incoming commands. Since the calls are blocking, there is a command queue of 1 for each Hardware Component.

The Hardware Components are implemented by two functions: ```_schedule```, which allows a command to be scheduled for execution, or ```_execute_hardware```, which executes scheduled commands. These functions need to communicate closely, but also require to be thread safe, since ```_schedule``` will be called from an execution thread and ```_execute_hardware``` will be called from a hardware thread. This is done in the Computer BIOS software, however.