This page is about the Hardware Emulation within the simulation. To this end, there are three components the hardware calls upon, with different types of PCI devices to support them. Additionally, there is a fourth, invisible component: the simulated Computer itself, which functions as a Bios.

## 0. Computer
In the C++ code, this is the class that binds the Computer together. It holds slots for various types of CPUs, memory and hard disks, and can attach to any number of PCI devices. Additionally, it also holds the important function of initializing all components, which includes reserving memory in the real-world OS, and loads the EEPROM into memory upon booting. Finally, the Computer functions as gate between the real world and the simulated computer; it is what lets the hardware run concurrent to the execution of the code, and handles the scheduling in detail. For the detailed description of operations, see the Computer page.

## 1. CPU
This is the executive unit of the Computer. There are different types, each with their own instruction set and clock speed. Generally, the CPU is responsible for the following tasks:
- It is supposed to execute instruction-for-instruction from memory
- It has registers to temporarily store computations

For more information, see the CPU page.

## 2. Memory
This is the unit of that creates virtual memory for the computer. See its page for a detailed explanation.

## 3. Hard Drive
The hard drive is what allows permanence for a Computer, in that it allows the computer to store data for use in between bootups. See the page for more details.

## 4. PCI
Finally, the PCI devices is what extends a computer beyond mere computational abilities. Examples of PCI devices include a network card, a graphics card or an encryption card. Each computer has it's own maximum number of PCI devices that can be connected, but assume this is at least two. For more information, see the page about PCI devices.