The Chaos v1.0.0 Instruction Set is the first ever instruction set that runs on in the simulation. It features basic binary operations and memory operations, and creates therefore the simplest and easiest instruction set.

This instruction set's string identifier is: ```Chaos1_0_0```.

## Instruction Description
### Binary operations
The Chaos v1.0.0 Instruction Set features the following binary operations:
- The SET-instruction simply stores a constant value or copies data from one location to the other.
- The ADD-instruction adds two values.
- The SUB-instruction subtracts two values.
- The MULT-instruction multiplies two values.
- The DIV-instruction divides two values.
- The SHFL-instruction performs a left-shift on a byte.
- The SHFR-instruction performs a (logical) right-shift on a byte.
- The SHFRA-instruction performs a (argithmic) right-shirt on a byte.
Any of these operations work on register or constant values. See below for more details about that.

### Memory operations
Then, there are also three memory operations:
- The MEM_READ-instruction reads from memory and stores the result in a register.
- The MEM_WRITE-instruction writes a constant or register value to memory.

### Miscellaneous
Finally, there are two instructions that don't fall in either category:
- The OUT-instruction is a bit of a hack, as it output the value of a register to the C++ stdout. Is useful for testing, though.
- The END-instruction shuts the computer down.

## Assembly Syntax
For each of the above instruction, there is a matching syntax in the Chaos Assembly Language. This syntax is human-readable, and aims to be a human-understandable entry to the Chaos Instruction Set.

For all instructions holds the following. When a value is a number, that value is taken as a decimal value. When the value is preceded by '0x', then that value is interpreted as a hexidecimal. Note that if the value is larger than 64 bit (i.e., 16 hexadecimal characters long) an error is thrown as the computer itself is able to handle up to 64-bit numbers. The same applies to normal decimals of course, except that that boundry is less easily defined. Finally, aside from these constants, registers can also be used as 'variables'. These are denoted by a '$' followed by a number ranging 0-15 to indicate a register.

### Binary operations
The Binary operations all follow the same convention, as all of them work on one output and two input values or registers. First, there is the instruction followed by a register or memory indicator. Then, two registers, memory values or constants follow that are added. The output is stored in the first register.

A complete per-instruction overview:
- The SET0instruction: ```SET <out_reg> <value>```
- The ADD-instruction: ```ADD <out_reg> <value_1> <value_2>```
- The SUB-instruction: ```SUB <out_reg> <value_1> <value_2>```
- The MULT-instruction: ```MULT <out_reg> <value_1> <value_2>```
- The DIV-instruction: ```DIV <out_reg> <value_1> <value_2>```
- The SHFL-instruction: ```SHFL <out_reg> <value_1> <value_2>```
- The SHFR-instruction: ```SHFR <out_reg> <value_1> <value_2>```
- The SHFRA-instruction: ```SHFRA <out_reg> <value_1> <value_2>```

### Memory operations
The memory operations are very simple. They both have a register to read to or write from and an address to indicate the memory position.
- The MEM_READ-instruction: ```MEM_READ <out_reg> <address>```
- The MEM_WRITE-instruction: ```MEM_WRITE <address> <value>```

### Miscellaneous
These instructions have their own syntax. The END instruction has no arguments, as it always just stops the program. The OUT-instruction can show either a register value or a constant.
- The OUT-instruction: ```OUT <value>```
- The END-instruction: ```END```

## Machine Syntax
The compiled version of each instruction is even more technical and strict than the already very machine-like assembly syntax.
### Binary operations
Every binary instruction has the following structure. Each of them has a base number that indicates the instruction, but they are now coming in four versions: one version where both values are constants, one version where both values are registers, one version where only the first value is a register and one version where only the second version is a register. This saves a lot of bytes to be stored, as values take up 8 bytes but registers only 1. To this end, the complete list is given below, but grouped by instruction:

The Binary operations have the following binary syntax:
- SET-instruction:
  - ```0x00 <1,register_out> <8,value>```
  - ```0x01 <1,register_out> <1,register>```
- ADD-instruction:
  - ```0x02 <1,register_out> <8,value_1> <8,value_2>```
  - ```0x03 <1,register_out> <1,register> <8,value>```
  - ```0x04 <1,register_out> <8,value> <8,register>```
  - ```0x05 <1,register_out> <1,register_1> <1,register_2>```
- SUB-instruction:
  - ```0x06 <1,register_out> <8,value_1> <8,value_2>```
  - ```0x07 <1,register_out> <1,register> <8,value>```
  - ```0x08 <1,register_out> <8,value> <8,register>```
  - ```0x09 <1,register_out> <1,register_1> <1,register_2>```
- MULT-instruction:
  - ```0x0A <1,register_out> <8,value_1> <8,value_2>```
  - ```0x0B <1,register_out> <1,register> <8,value>```
  - ```0x0C <1,register_out> <8,value> <8,register>```
  - ```0x0D <1,register_out> <1,register_1> <1,register_2>```
- DIV-instruction:
  - ```0x0E <1,register_out> <8,value_1> <8,value_2>```
  - ```0x0F <1,register_out> <1,register> <8,value>```
  - ```0x10 <1,register_out> <8,value> <8,register>```
  - ```0x11 <1,register_out> <1,register_1> <1,register_2>```
- SHFL-instruction: ```0x04 <1/dest_reg> <1/value_reg>```
  - ```0x12 <1,register_out> <8,value_1> <8,value_2>```
  - ```0x13 <1,register_out> <1,register> <8,value>```
  - ```0x14 <1,register_out> <8,value> <8,register>```
  - ```0x15 <1,register_out> <1,register_1> <1,register_2>```
- SHFR-instruction:
  - ```0x16 <1,register_out> <8,value_1> <8,value_2>```
  - ```0x17 <1,register_out> <1,register> <8,value>```
  - ```0x18 <1,register_out> <8,value> <8,register>```
  - ```0x19 <1,register_out> <1,register_1> <1,register_2>```
- SHFRA-instruction:
  - ```0x1A <1,register_out> <8,value_1> <8,value_2>```
  - ```0x1B <1,register_out> <1,register> <8,value>```
  - ```0x1C <1,register_out> <8,value> <8,register>```
  - ```0x1D <1,register_out> <1,register_1> <1,register_2>```

The <> indicate what value is there. Before the comma indicates the length (in bytes) of that field, and after the comma shows possible types.

### Memory operations
The MEM_READ instruction first has register in which it is to be written (1 byte) and then the address from which it should read (8 bytes). Alternatively, this value can be stored in a register. The MEM_WRITE instruction is similar to this, except that it has the address to which to write first and then the register or constant from which to read. Note that this one has four variants therefore, as both the address as the value can be in a register.

The memory operations have the following binary identifiers:
- MEM_READ-instruction:
  - ```0x1E <1,register_out> <8,address>```
  - ```0x1F <1,register_out> <1,register>```
- MEM_WRITE-instruction:
  - ```0x20 <8,address> <8,value>```
  - ```0x21 <1,register> <8,value>```
  - ```0x22 <8,address> <8,register>```
  - ```0x23 <1,register_1> <1,register_2>```

### Miscellaneous
The END instruction only has one variant, as there are no arguments. The OUT-instruction has two, one for the register and one for the value case.
- OUT-instruction:
  - ```0x24 <8/value>```
  - ```0x25 <1/register>```
- END-instruction: ```0x26```
