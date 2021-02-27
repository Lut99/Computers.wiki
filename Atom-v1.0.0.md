Although the Chaos assembly language was meant to be the first language to run on the simulation, it never quite got there. Instead, we present its more mature replacement: the Atom instruction set and assembly language.

Atom is designed to be a simple, yet powerful instruction set focused on high-performance in our simulation. In particular, it's designed as a hybrid between a RISC and a CISC: provide the basic instruction set, but provide optimised instructions when needed.

The current version of the instruction set is described below. For old versions, refer to our [archive]().

## General
Since Atom is a hybrid between RISC and CISC, it is designed with only basic operations in mind but optimisations (i.e., directly-implemented functions) that are available as extra extensions. Additionally, like CISC operations, it also supports different kind of arguments for each function so that some basic things like memory indexing or constant loading are abstracted and optimised away.

The instruction set is designed for use with 8-byte word lengths (i.e., 64-bit machines).

### Instruction arguments
Instructions in Atom are thus indicated by two opcodes, one byte each. The first opcode defines the instruction, whereas the second defines the layout of the arguments. Atom supports the following types of arguments:
 - ```const```: a 64-bit number representing either an integer or a floating-point constant. The operations determines which is which
 - ```reg8```: an 8-bit number referencing a register. Only the rightmost 8 bits will be used. If writing to that location, the other 56 bits are untouched.
 - ```reg16```: an 8-bit number referencing a register. Only the rightmost 16 bits will be used. If writing to that location, the other 48 bits are untouched.
 - ```reg32```: an 8-bit number referencing a register. Only the rightmost 32 bits will be used. If writing to that location, the other 32 bits are untouched.
 - ```reg64```: an 8-bit number referencing a register. The entire register will be used.
 - ```addr8```: a 64-bit number representing a memory address. The number itself won't be used, but rather the single byte stored at that address.
 - ```addr16```: a 64-bit number representing a memory address. The number itself won't be used, but rather the two bytes stored starting at that address.
 - ```addr32```: a 64-bit number representing a memory address. The number itself won't be used, but rather the four bytes stored starting at that address.
 - ```addr64```: a 64-bit number representing a memory address. The number itself won't be used, but rather the eight bytes stored starting at that address.
 - ```regaddr8```: an 8-bit number referencing a register, which itself contains a memory address. The operation will be performed on the byte referenced by that address.
 - ```regaddr16```: an 8-bit number referencing a register, which itself contains a memory address. The operation will be performed on the two bytes starting at that address.
 - ```regaddr32```: an 8-bit number referencing a register, which itself contains a memory address. The operation will be performed on the four bytes starting at that address.
 - ```regaddr64```: an 8-bit number referencing a register, which itself contains a memory address. The operation will be performed on the eight bytes starting at that address.

The specific instructions are discussed below.

## Basic arithmetic
The first function of any instruction set is to perform the essential arithmetic operations that allow computing to happen. The most basic set of integer instructions that Atom supports are addition, subtraction, multiplication and division. These same operations also have a floating-point equivalent.