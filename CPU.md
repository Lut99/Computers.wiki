The CPU is the baseclass for all execution units in the Computer Project. Below is a list of all CPU Models that are currently implemented.

## CPU: Registers
Before any command can be executed, there has to be a register file in which data for computation can be stored. This is implemented as an array of 16 longs, which can be manipulated with either the ```reg_read``` or the ```reg_write``` functions. Of both, there are multiple versions to only get the last X bytes. For ```reg_read```, these are the functions: ```reg_read_4```,  ```reg_read_2``` and ```reg_read_1```. The function ```reg_write``` is overloaded to accept either longs, integers, shorts or chars.

## CPU: Instruction Fetch
To run an instruction, it first has to be loaded from main memory. This is done by the supplied function ```mem_fetch``` in the CPU. This function goes to memory to fetch the command byte, and then parses the next X bytes as argument for that command. It is returned as an Instruction object.

Note that, for now, memory fetching is executed on the software threads and therefore interfaces _directly_ with the main memory. For all other memory operations, the functions ```mem_read``` and ```mem_write``` should be used, as these do make use of the Computer Hardware thread.

## CPU: Execution Stage
The first thing that happens during the execution stage is that the CPU calls ```mem_fetch``` to obtain the next instruction. Then, once that is done, the CPU calls the Instruction's ```exec``` function with itself to let it run the instruction. Finally, it moves the program counter enough forward to read the next instruction.