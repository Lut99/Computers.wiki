The Computer-class functions as the base part of the hardware simulation, and is therefore the root of the tree of hardware components. Most interestingly, it instantiates the computer when booted (by loading the EEPROM) and then facilitates communication between the Software Thread(s) and the Hardware Thread.

A description of all its functionality, in detail, can be found below.

## Computer Instantiation
The first job (both conceptually and chronologically) for the Computer is to instantiate the computer by loading its EEPROM. In real-life computers, the EEPROM would contain some sort of Bios, which might instantiate hardware and choose a disk to start-up from, which it then does. This loading is simply done by finding the bios.eeprom file in the Computer's folder, and loading every byte of that to the first addresses of the Computer's memory. Then, it starts execution by pointing the CPU's instruction pointer and letting it do its thing.


// Below is old.

The Computer-class is the very basic part of a simulated computer. Below is described how it should work.

## 1. Component Overview
The computer is in charge of all components, and should therefore provide access between them. It holds references to all stored components - that is, the CPU, Memory (RAM), Hard Drive and associated PCI devices - and passes itself as reference to the CPU, so that instruction can access any of these. This functionality is simple, but vital.

## 2. Hardware Concurrency
For now, each instruction is only able to access memory or hard disks and should then sleep until the required result is achieved. This means that they perform _blocking_ operations to any component, which simplifies the implementation a lot. To do this, all hardware components extend the ```HardwareComponent``` class, which the Computer stores in the Component list. Then, it has a function that can be called from a separate thread that processes incoming commands. Since the calls are blocking, there is a command queue of 1 for each Hardware Component.

The Hardware Components are implemented by two functions: ```_schedule```, which allows a command to be scheduled for execution, or ```_execute_hardware```, which executes scheduled commands. These functions need to communicate closely, but also require to be thread safe, since ```_schedule``` will be called from an execution thread and ```_execute_hardware``` will be called from a hardware thread. This is done in the Computer BIOS software, however.

To provide for the Hardware Concurrency, the computer has two functions itself. One is ```execute_hardware```, which does the hardware part, and ```execute_software``` which executes the software part. Both make sure that they are thread-safe, i.e., vital function are run in locked areas. The hardware function will iterate over all the present hardware components, and lets each of those execute one command. The software function will execute the next instruction, unless the previous instruction isn't finished executing (it's waiting for hardware). If that's the case, is very quickly checks if the hardware operation is done, in which case it executes the next instruction, or not, in which case it simply returns without doing anything.

On top of that, the Computer class also interacts with Memory, the Hard Drive and any PCI devices. It is then responsible for pulling the software and hardware parts apart. It does so by maintaining a pointer to a ```Command``` class. This class describes a command for a certain HardwareComponent, and HardwareComponents can declared derivatives of this class to even be passed arguments. Upon calling ```execute_software```, the computer runs code. If that code calls upon hardware, then the computer schedules a new command. The next time that the function is called but there is a command waiting to be executed, it returns so other computers get a go. If ```execute_hardware``` is called, then the computer runs a command on the specified component if there is one, and not if there isn't.

To properly handle hardware calls, any hardware instruction should be implemented for two cases: one in which there is a command scheduled and it reacts to the result stored in it, and one in which there isn't a command scheduled and it schedules one. This means that hardware calls cost two cycles instead of one, with the added bonus of possible sleep in between the two cycles.

## 3. EEPROM Loading
The third functionality of the BIOS is to load an EEPROM file into memory. By default, this file is called "eeprom" and is seated in the same folder as the Computer itself. The file isn't checked on validity whatsoever, and is just copied 1:1. During execution, it is checked for possible correct instructions or not. Be aware, though, that no value checking is done - for example, a long might be interpreted as four separate bytes.