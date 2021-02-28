Although the Chaos assembly language was meant to be the first language to run on the simulation, it never quite got there. Instead, we present its more mature replacement: the Atom instruction set and assembly language.

Atom is designed to be a simple, yet powerful instruction set focused on high-performance in our simulation. In particular, it's designed as a hybrid between a RISC and a CISC: provide the basic instruction set, but provide optimised instructions when needed. It is also designed with running an operating system in mind, and thus provides some extra functionality for OS security and support.

The current version of the instruction set is described below. For old versions, refer to our [archive]().

## General
Since Atom is a hybrid between RISC and CISC, it is designed with only basic operations in mind but optimisations (i.e., directly-implemented functions) that are available as extra extensions. Additionally, like CISC operations, it also supports different kind of arguments for each function so that some basic things like memory indexing or constant loading are abstracted and optimised away.

The instruction set is designed for use on 64-bit word machines, so it expects that its constants, registers and addresses are all that many bytes.

### Instruction arguments
Instructions in Atom are thus indicated by three opcodes, one of one byte and two of half a byte. The first opcode defines the instruction that is executed, where as the other byte specifies the layout of up to two arguments. Either argument can be any of the following list of argument types, where the hex-code indicates their value in the 4-bit opcode:
 - ```0x00```: Nothing, i.e., no argument given. Can never occur on only the first of the two argument opcodes, but can occur on just the second for single-argument operations.
 - ```0x01```: A 64-bit constant. The operation determines what kind of constant this is (most notably, signed/unsigned and integer or floating-point).
 - ```0x02```: Not used.
 - ```0x03```: Not used.
 - ```0x04```: An 8-bit integer representing the register to write to / read from. The entire register is used.
 - ```0x05```: An 8-bit integer representing the register to write to / read from. Only the last 32 bits of the register are used, where the first 32 bits are left untouched if the register is written to.
 - ```0x06```: An 8-bit integer representing the register to write to / read from. Only the last 16 bits of the register are used, where the first 48 bits are left untouched if the register is written to.
 - ```0x07```: An 8-bit integer representing the register to write to / read from. Only the last 8 bits of the register are used, where the first 56 bits are left untouched if the register is written to.
 - ```0x08```: A 64-bit number representing an address in memory. The processor assumes that a full word is addressed, and thus performs its operation on all 8 bytes starting at the given address.
 - ```0x09```: A 64-bit number representing an address in memory. The processor assumes that half a word is addressed, and thus performs its operation on 4 bytes starting at the given address.
 - ```0x0A```: A 64-bit number representing an address in memory. The processor assumes that a quarter word is addressed, and thus performs its operation on 2 bytes starting at the given address.
 - ```0x0B```: A 64-bit number representing an address in memory. The processor assumes that a single byte is addressed, and thus performs its operation on only the byte at the given address.
 - ```0x0C```: An 8-bit integer representing a register containing a memory address, where the data behind that memory address is used for the operation. Assumes the address points to a 64-bit word, so uses 8 bytes starting at the address in the given register.
 - ```0x0D```: An 8-bit integer representing a register containing a memory address, where the data behind that memory address is used for the operation. Assumes the address points to a 32-bit word, so uses 4 bytes starting at the address in the given register.
 - ```0x0E```: An 8-bit integer representing a register containing a memory address, where the data behind that memory address is used for the operation. Assumes the address points to a 16-bit word, so uses 2 bytes starting at the address in the given register.
 - ```0x0F```: An 8-bit integer representing a register containing a memory address, where the data behind that memory address is used for the operation. Assumes the address points to an 8-bit word, so uses only the byte at the address in the given register.

Note that not all argument types are applicable to each operation, and behaviour is undefined if the processor is given an incompatible match anyway. Also note that instructions that need to arguments, also need to extra opcode to specify the argument layout.

We will now give a full description of all the individual instructions supported by Atom.

## Basic arithmetic
The first function of any instruction set is to perform the essential arithmetic operations that allow computing to happen. The most basic set of integer instructions that Atom supports are addition, subtraction, multiplication, and division, each with a counterpart for floating-point arithmetic.