Although the Chaos assembly language was meant to be the first language to run on the simulation, it never quite got there. Instead, we present its more mature replacement: the Atom instruction set and assembly language.

Atom is designed to be a simple, yet powerful instruction set focused on high-performance in our simulation. In particular, it's designed as a hybrid between a RISC and a CISC: provide the basic instruction set, but provide optimised instructions when needed. It is also designed with running an operating system in mind, and thus provides some extra functionality for OS security and support.

First, we describe the Assembly Language, after which we describe the byte-representation of that language. Note that this contains only the instruction set and language for the current version; and since the versions are not guaranteed to be backwards compatible, we always recommend to check our [archive]() for your specific Atom version.

## Assembly Language
We will first describe the Assembly Language for Atom.

### Arguments
Atom instructions often support different argument layouts, like most CISC-architectures. The list that Atom supports from an assembly point of view is:
 - 

## Bytecode
Instructions in Atom are thus indicated by three opcodes, one of one byte and two of half a byte, and then the correct number of bytes that list the argument values of each instruction. Like with the Assembly, we'll first discuss the layout of the arguments and how the processor distinguishes between them before we describe the instructions themselves.

### Instruction arguments
 The first opcode defines the instruction that is executed, where as the other byte specifies the layout of up to two arguments. Either argument can be any of the following list of argument types, where the hex-code indicates their value in the 4-bit opcode:
 - ```0x00```: Nothing, i.e., no argument given. Can never occur on only the first of the two argument opcodes, but can occur on just the second for single-argument operations.
 - ```0x01```: A 64-bit constant. The operation determines what kind of constant this is (most notably, signed/unsigned and integer or floating-point).
 - ```0x02```: An 8-bit number representing the register to write to / read from. Only the last four bits are used, where the first four indicate how many words to access in the register: ```0x10``` would mean only the last byte, ```0x20``` only the last two, ```0x40``` only the last four and ```0x80``` the entire register.
 - ```0x03```: An 8-bit integer representing a register containing a memory address, where the data behind that memory address is used for the operation. Only the last four bits are used, where the first four indicate how many words to access in memory starting at the address: ```0x10``` would mean only the byte at the memory location, ```0x20``` would mean that byte plus another, ```0x40``` would mean four bytes and ```0x80``` would mean a full word of eight bytes.
 - ```0x04```: A 64-bit number representing an address in memory. The processor assumes that a full word is addressed, and thus performs its operation on all 8 bytes starting at the given address.
 - ```0x05```: A 64-bit number representing an address in memory. The processor assumes that half a word is addressed, and thus performs its operation on 4 bytes starting at the given address.
 - ```0x06```: A 64-bit number representing an address in memory. The processor assumes that a quarter word is addressed, and thus performs its operation on 2 bytes starting at the given address.
 - ```0x07```: A 64-bit number representing an address in memory. The processor assumes that a single byte is addressed, and thus performs its operation on only the byte at the given address.

where the values ```0x08``` - ```0x0F``` are unused.

Note that not all argument types are applicable to each operation, and behaviour is undefined if the processor is given an incompatible match anyway. Also note that instructions that need no arguments, also need no extra opcode to specify the argument layout.

## Basic arithmetic
The first function of any instruction set is to perform the essential arithmetic operations that allow computing to happen. The most basic set of integer instructions that Atom supports are addition, subtraction, multiplication, and division, each with a counterpart for floating-point arithmetic.