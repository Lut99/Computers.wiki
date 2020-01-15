The Chaos v1.0.0 Instruction Set is the first ever instruction set that runs on in the simulation. It features basic binary operations and memory operations, and creates therefore the simplest and easiest instruction set.

This instruction set's string identifier is: ```1_0_0```.

## Instruction Description
### Binary operations
The Chaos v1.0.0 Instruction Set features the following binary operations:
- The ADD-instruction adds two values.
- The SUB-instruction subtracts two values.
- The MULT-instruction multiplies two values.
- The DIV-instruction divides two values.
- The SHFL-instruction performs a left-shift on a byte.
- The SHFR-instruction performs a (logical) right-shift on a byte.
- The SHFRA-instruction performs a (argithmic) right-shirt on a byte.
Any of these operations work on register or constant values. However, they can also replace the REAP-call from the memory instructions (see below) and therefore speedup one memory operation.

### Register operations
Secondly, there are also two register operations that are used to set registers:
- The REG_SET-instruction sets a register to a constant value.
- The REG_CPY-instruction sets a register to the value of another register.

### Memory operations
Then, there are also three memory operations:
- The MEM_READ-instruction initiates a memory access call.
- The MEM_WRITE-instruction initiates a memory write call.
- The MEM_REAP-instruction stores the result from a memory call in the specified register.
Just as with binary operations, MEM_WRITE can also use values from the previous memory call to speedup memory-to-memory copying.

### Miscellaneous
Finally, there is one instruction that doesn't fall in either category:
- The OUT-instruction is a bit of a hack, as it output the value of a register to the C++ stdout. Is useful for testing, though.
- The END-instruction shuts the computer down.

## Instruction Syntax
Each instruction has a binary syntax, that is explained here.
### Binary operations
Every binary instruction follows the same syntax, as each of them requires two values to operate. These values are stored in two registers, which are indicated by two chars. The first register specified is the 'source'-register, in which the result is also stored. It is also the value that would precede the operator, e.g., the to-be-shifted byte in a shift-operation. The second register is the 'value'-register, which is the value that would follow the operator. If this value is -1, however, than the 'value'-register is replaced by the value returned by the most recent memory operation.

The Binary operations have the following binary syntax:
- ADD-instruction: ```0x00 <1/dest_reg> <1/value_reg>```
- SUB-instruction: ```0x01 <1/dest_reg> <1/value_reg>```
- MULT-instruction: ```0x02 <1/dest_reg> <1/value_reg>```
- DIV-instruction: ```0x03 <1/dest_reg> <1/value_reg>```
- SHFL-instruction: ```0x04 <1/dest_reg> <1/value_reg>```
- SHFR-instruction: ```0x05 <1/dest_reg> <1/value_reg>```
- SHFRA-instruction: ```0x06 <1/dest_reg> <1/value_reg>```
Constant binary numbers are, well, constant, and others are specified by <>. Before the slash indicates the number of bytes, and after is a very brief reminder of what it does.

### Register operations
While the syntax of REG_CPY very closely mimics the syntax of binary operations (except that is has no support for instant memory reading), the REG_SET has it's own syntax. First is the char specifying what register to set, and then there is a long (8 chars) specifying the value new value.

The register operations have the following binary identifiers:
- REG_SET-instruction: ```0x07 <1/dest_reg> <8/constant>```
- REG_CPY-instruction: ```0x08 <1/dest_reg> <1/value_reg>```

### Memory operations
The MEM_READ and MEM_WRITE instructions have similar syntaxes. The first value, given as char, represents the register in which the address is stored of the to be accessed memory address. For MEM_READ, that is all, as the result register must be specified in the following operation. For MEM_WRITE, then follows a char with the given register. The MEM_READ instruction 

The memory operations have the following binary identifiers:
- MEM_READ-instruction: ```0x09 <1/addr_reg>```
- MEM_WRITE-instruction: ```0x0A <1/dest_addr_reg> <1/value_reg>```
- MEM_REAP-instruction: ```0x0B <1/dest_reg>```

### Miscellaneous
The OUT-instruction is a little special, as it only takes one char, namely the register which is prints to the output. It too can use instant memory reading to display the value of the last MEM_READ call. Finally, there is also the END instruction, which takes no arguments.

The miscellaneous instructions have the following binary identifiers:
- OUT-instruction: ```0x0C <1/value_reg>```
- END-instruction: ```0x0D```

## Assembly Syntax
Each instruction also has a readable, Chaos Assembly Language counterpart.
### Binary & Memory operations
Each binary operation is preceded by it's alphabetical ID (see the list above) and then the two registers on which it works. A register is indicated by ```$regX```, where X can be replaced with the correct value. Note that registers are zero-indexed, so the first register is ```$reg0``` and the last one is ```$reg15```.
Additionally, by writing ```<regX```, the address stored in that register is used instead. This is compiled to a MEM_READ instruction first, and then using the returned value in the correct operation.
Note that an explicit MEM_READ will be expanded to a MEM_READ and a MEM_REAP, which means that this will too require a second register denoting the return register, unlike it's binary syntax.
### Registry operations
While the syntax of the REG_CPY is the same as binary and memory operations (except that ```<regX``` is not supported), the syntax of REG_SET is very different. Instead of a second register, either a number or hexadecimal value (0x...) must be typed to indicate a constant. When choosing the latter, any non-specified bits are set to 0. This means that, for example, 0xFF would expand to 0x000000FF, as the registers are 64-bit.
### Miscellaneous
The OUT instruction has a simply syntax, as only one register is required. Just as with binary and memory operations, it supports the ```<regX``` syntax to display memory values. The END instruction has no arguments, just it's alphabetical ID.