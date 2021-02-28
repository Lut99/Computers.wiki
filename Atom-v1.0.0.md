Although the Chaos assembly language was meant to be the first language to run on the simulation, it never quite got there. Instead, we present its more mature replacement: the Atom instruction set and assembly language.

Atom is designed to be a simple, yet powerful instruction set focused on high-performance in our simulation. In particular, it's designed as a hybrid between a RISC and a CISC: provide the basic instruction set, but provide optimised instructions when needed. It is also designed with running an operating system in mind, and thus provides some extra functionality for OS security and support.

First, we describe the Assembly Language, after which we describe the byte-representation of that language. Note that this contains only the instruction set and language for the current version; and since the versions are not guaranteed to be backwards compatible, we always recommend to check our [archive]() for your specific Atom version.

## Assembly Language
We will first describe the Assembly Language for Atom. The language exists of a series of instructions, each of which are translated pretty much directly to binary code by the assembler. This means that the sequence of instructions matters very much, not just in terms of order but also in terms of addresses. Since it's a stream of bytes, each instruction represents a certain number of bytes (see the 'Bytecode' section), which advanced the internal counter the moment the assembler parses and compiles them. This matters a lot when jumping around in the code.

We will now go through all the statements and operations supported by this version of Atom. Note that there aren't that many explicit memory operations, as most things are done implicitly by choosing different arguments.

### Meta statements
There are some statements that is not really used to execute code, but rather to facilitate that or to make life for the programmer easier.

The first of these are labels. A label is defined by the regular expression ```/^[a-zA-Z][a-zA-Z0-9]*:$/```, and can later be used to reference to that specific point in the code. Specifically, whenever a label is defined, the memory address at that point in the stream of data and instructions is linked to it. This means that when used later as an argument (see below), that memory address is used instead. Very useful for jumping around in your program.

The second of the meta statements are the ```.data```-instructions. These can be followed by any number of constants (see the 'Arguments' section), which are then literally pasted as 64-byte constants in the resulting binary file. Very useful for when data needs to be embedded in the executable, like strings or long number sequences.

The final of the meta statements are simply comments. Comments can either be '#' (like most scripting languages), or the C-style '//' and '/* ... */'. Comments are ignored by the assembler, and thus mostly useful to you, the programmer.

### Argument expressions
Atom instructions often support different argument layouts, like most CISC-architectures. We will now give a full list of arguments that can be passed to Atom instructions, where we first give a regular expression on how the assembler recognises them, and then we give a description of that argument type:
 - ```/^[0-9]+U?$/```: An integer constant. Can be any value represented by a 64-bit unsigned number. Can be used whenever a ```<CONST>``` is allowed.
 - ```/^(-)[0-9]+S$/```: An integer constant. Can be any value represented by a 64-bit signed number. Can be used whenever a ```<CONST>``` is allowed.
 - ```/^[0-9]*\.[0-9]+```: A floating-point constant. Can be any value represented by a double-precision floating point, although the assembler also takes care of rounding for you. Can be used whenever a ```<CONST>``` is allowed.
 - ```/^0b[01]+$/```: A bit constant, consisting of anywhere between 1 and 64 bits. Any constants smaller than 64 bits are prepended by zeroes. Can be used whenever a ```<CONST>``` is allowed.
 - ```/^0x[0-9A-Fa-f]+$/```: A hex constant, consisting of anywhere between 1 and 16 characters. Any constants smaller than 16 characters are prepended by zeroes. Can be used whenever a ```<CONST>``` is allowed.
 - ```/^\$[0-9]+(:[0-9])?$/```: A specific register to use, ranging anywhere from 0-15 (although some processors might support less registers). If the ':' followed by a number is given, only uses that many bytes in the register instead of the entire register. For example, ```$2:2``` would only reference the last two bytes in register 2. Can only be 1, 2, 4 or 8. Note that the unreferenced bytes are left unmodified if the register is used to write to. Can be used whenever a ```<REG>``` is allowed.
 - ```/^\(0x[0-9A-Fa-f]+(:[0-9])?\)$/```: A memory address as a hex-constant. Like normal hex constants, can be ranging anywhere from 1-16 characters, where zeroes are prepended as needed. This kind of syntax means the value in memory behind the given address is used. If the ':' followed by a number is given, then that many bytes starting from the given address are accessed instead of just that byte. Can only be 1, 2, 4 or 8. Can be used whenever an ```<ADDR>``` is allowed.
 - ```/^\(\$[0-9]+(:[0-9])?\)$/```: A memory address stored in the given register. This kind of syntax means the value in memory behind the  address stored in the given register is used. If the ':' followed by a number is given, then that many bytes starting from the given address are accessed instead of just that byte. Can only be 1, 2, 4 or 8. Can be used whenever an ```<ADDR>``` is allowed.
 - ```/^\([a-zA-Z][a-zA-Z0-9]*(:[0-9])?\)$/```: A memory address as defined by a specific label. The label must be defined somewhere in the file. This kind of syntax means that value in memory behind the given address is used. If the ':' followed by a number is given, then that many bytes starting from the given address are accessed instead of just that byte. Can only be 1, 2, 4 or 8. Can be used whenever an ```<ADDR>``` is allowed.

### Mathmatical operations
The first kind of operations that the Atom instruction set supports are arguably one of the most important, and are the arithmetic, bitwise and logical operations. We give a full list here, where we first specify the keyword to use for that instruction followed by what type(s) of arguments may be given:
 - ```.add <REG|ADDR> <CONST|REG|ADDR>```: Performs integer addition on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.sub <REG|ADDR> <CONST|REG|ADDR>```: Performs integer subtraction on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.mul <REG|ADDR> <CONST|REG|ADDR>```: Performs integer multiplication on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.div <REG|ADDR> <CONST|REG|ADDR>```: Performs integer divide on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.fadd <REG|ADDR> <CONST|REG|ADDR>```: Performs floating-point addition on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.fsub <REG|ADDR> <CONST|REG|ADDR>```: Performs floating-point subtraction on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.fmul <REG|ADDR> <CONST|REG|ADDR>```: Performs floating-point multiplication on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.fdiv <REG|ADDR> <CONST|REG|ADDR>```: Performs floating-point divide on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.band <REG|ADDR> <CONST|REG|ADDR>```: Performs the bitwise AND on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.bor <REG|ADDR> <CONST|REG|ADDR>```: Performs the bitwise OR on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.bnot <REG|ADDR> <CONST|REG|ADDR>```: Performs the bitwise NOT the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.bxor <REG|ADDR> <CONST|REG|ADDR>```: Performs the bitwise XOR the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.shl <REG|ADDR> <CONST|REG|ADDR>```: Shifts the first value _n_ places to the left, where _n_ is the second value. The result is stored in the register or behind the memory address given as first argument. All new bits are zeroes.
 - ```.shr <REG|ADDR> <CONST|REG|ADDR>```: Shifts the first value _n_ places to the right, where _n_ is the second value. The result is stored in the register or behind the memory address given as first argument. Performs arithmetic shift, so all new bits are either zeroes or ones, depending on that leftmost bit of the value to shift.
 - ```.land <REG|ADDR> <CONST|REG|ADDR>```: Performs the logical AND on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.lor <REG|ADDR> <CONST|REG|ADDR>```: Performs the logical OR on the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.lnot <REG|ADDR> <CONST|REG|ADDR>```: Performs the logical NOT the two values given. The result is stored in the register or behind the memory address given as first argument.
 - ```.lxor <REG|ADDR> <CONST|REG|ADDR>```: Performs the logical XOR the two values given. The result is stored in the register or behind the memory address given as first argument.

### Control-flow operations
Another very important group of instructions are the operations concerning themselves with the control flow of the program. Again, we give a full list, where we first define the keyword and then the arguments allowed:
 - ```.cmp <CONST|REG|ADDR> <CONST|REG|ADDR>```: Compares two given values, and sets processor flags appropriately so that there may be jumped on them.
 - ```.jmp <ADDR>```: Always jumps to the given location in memory and resumes execution there.
 - ```.jeq <ADDR>```: If the most recent ```.cmp```-instruction set the flags such that the two values are equal, then this jumps to the given address in memory.
 - ```.jne <ADDR>```: If the most recent ```.cmp```-instruction set the flags such that the two values are _not_ equal, then this jumps to the given address in memory.
 - ```.jgt <ADDR>```: If the most recent ```.cmp```-instruction set the flags such that the first value is greater than the second, then this jumps to the given address in memory.
 - ```.jge <ADDR>```: If the most recent ```.cmp```-instruction set the flags such that the first value is greater than or equal to the second, then this jumps to the given address in memory.
 - ```.jlt <ADDR>```: If the most recent ```.cmp```-instruction set the flags such that the first value is greater than the second, then this jumps to the given address in memory.
 - ```.jle <ADDR>```: If the most recent ```.cmp```-instruction set the flags such that the first value is greater than or equal to the second, then this jumps to the given address in memory.

### Miscellaneous operations
The final group of instructions are miscellaneous operations, that perform a wide variety of important tasks:
 - ```.set <REG|ADDR> <CONST|REG|ADDR>```: Depending on the arguments given, either loads a register with the given constant value, performs register-to-register copy, loads bytes from memory into the given register, sets a memory location to a given constant, writes a register to memory or performs memory-to-memory copy.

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