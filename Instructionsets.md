Instructionsets in the Chaos Assembly determine what operations are available and how they are implemented. Each CPU Model supports it's own Instruction Set, that may be different editions of the same Instruction Set, or an entirely different one that functions better for a different situation.

Existing Instruction Sets can be found in their Wikipages in the sidebar.

## Instructions
Each instruction is represented as an Instruction object. This object has three stages of life:
1. Constructing
2. Fetching
3. Executing

The first stage, Constructing, is a simple one. It basically defines what the command is for that particular instruction and how many bytes of arguments it uses. This is passed to the Constructor of the Instruction baseclass, which then saves these as constants. The second stage, fetching, can be thought of as the initialization of the instruction. In this stage, it receives the raw bytes and stores them in the Instruction derived class itself for quick access. The final stage, the executing stage, is self-describing as this is the actual execution step.

Each derived class is supposed to overwrite ```fetch``` and ```exec```, which implement stage 2 and 3 respectively. This way, each instruction holds information about itself at runtime, and can easily and uniformly be executed.

## Base class
The ```InstructionSet``` baseclass is a static, abstract class that has three functions: ```get_instr```, ```get_name``` and ```get_version```. Each of these are constant, and return the values appropriate for the current InstructionSet. Therefore, each InstructionSet itself is a derived class of this one, with the functions overwritten. The real difference in the InstructionSets lies of course in the ```get_instr``` function, which returns an Instruction object for the given command. Which derived Instruction class this exactly is, that is up to the Instruction Set to implement.
