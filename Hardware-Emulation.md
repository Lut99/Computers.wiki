The simulation emulates custom hardware, which is used to allow the computer to run instructions in a simulated but realistic manner. First, there is the Computer itself, which functions as the BIOS and motherboard in this simulation. On this motherboard, we have several components, of which there is at least a CPU, a hard drive and a memory bank. These components talk to each other using one or more simplified system busses which are the communication channels between the modules.

In terms of simulation, all of these are simulated on two threads: first, there is the CPU- slash Main- slash Software-thread, on which the CPU lives. The other modules are all handled by the second, the Hardware thread, to simulate the CPU waiting for hardware to do stuff. The Software thread runs at the clockspeed of the CPU, executing one instruction per cycle and sleeping otherwise. The Hardware thread, on the other hand, runs uncapped, allowing the hardware to be much faster in many cases. 

Note that the BIOS lives on neither, as that is the part that instantiates the threads and prepares the computer to begin execution (including loading the EEPROM or similar), and therefore runs outside of the threads.

The following (types of) components are currently supported in the Simulation:
 - BIOS / Computer
 - CPU
 - Random-Access Memory Bank
 - IO Modules
 - Extension Modules

(Below is old)

## 0. Computer
In the C++ code, this is the class that binds the Computer together. It holds slots for various types of CPUs, memory and hard disks, and can attach to any number of PCI devices. Additionally, it also holds the important function of initializing all components, which includes reserving memory in the real-world OS, and loads the EEPROM into memory upon booting. Finally, the Computer functions as gate between the real world and the simulated computer; it is what lets the hardware run concurrent to the execution of the code, and handles the scheduling in detail. For the detailed description of operations, see the Computer page.

## 1. CPU
This is the executive unit of the Computer. There are different types, each with their own instruction set and clock speed. Generally, the CPU is responsible for the following tasks:
- It is supposed to execute instruction-for-instruction from memory
- It has registers to temporarily store computations

For more information, see the CPU page.

## 3. Hardware Components
Hardware Component is the baseclass for all other components. This allows each of them to have a separate hardware functionality, which is usually the operations performed on them, and a software functionality, which is the instruction that accesses them. This allows the CPU to enter a 'sleep' state (if needed), freeing up computation times for CPUs that are still running. Additionally, by utilizing multiple hardware execution threads, it can be attempted to increase the hardware virtualization speed without altering the computer's clock cycle.

Components that derive from the Hardware Components are Main Memory, Hard Drives and PCI Devices. The latter is a baseclass itself. For more information on each of these components, see their respective Wiki pages.