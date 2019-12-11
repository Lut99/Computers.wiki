The Chaos Compiler can be thought of as a library of instructionset-specific compilers. It offers the ```chaos_make``` executable, which then compiles a ```.chaos``` source file to a binary executable. ```chaos_make``` must be called with three flags:
- ```-s``` or ```--src```: this is followed by the path to the source file
- ```-o``` or ```--out```: this specifies the path to the resulting executable
- ```-i``` or ```--instr```: this uses a unique ID to specify the instruction set used. To see a list of instruction set IDs, see the Instruction Set Wiki page.

## Compiler functionality
Now follows a description of how the compilers compiles a source file.
### Step 1: Pre-parsing
Pre-parsing is done uniformly for every instruction set and is therefore handled by the main compiler. The pre-parsing exists mainly out of removing comments and removing whitespaces. The result is put in a ```.chaos-preparsed``` file, which has the same name as the source file. In principle, this file is deleted after compilation is done, unless the ```--keep-preparse``` flag is given.

### Step 2: Compiler macros