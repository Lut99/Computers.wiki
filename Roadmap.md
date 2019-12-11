The roadmap for the Computer simulation is long, and involves a lot of work. See below for a per-version list of things to do.

## Version 1.0
For 1.0, the main goal is to have the essential hardware part up and running, and to be able to compute simple operations in a limit instruction set.

Done?  | Task
------ | -------------
Yes    | Create HardwareComponent baseclass
Yes    | Create the basic Memory
Yes    | Create the basic Bios (EEPROM loading, hardware separate execution, thread sleep status, memory access)
Yes    | Create the basic CPU
Yes    | Create an Instruction Set
Yes    | Create the first CPU
No     | Create the first edition Chaos Compiler
No     | Take a look at VSCode integration
No     | Create simple world (dumb scheduling, one execution thread, one hardware thread, output to terminal)

## Future Work
Things that aren't on the roadmap now, but I do want to add are (not ordered):
- GreeC Programming Language
- Athena OS
- Multiple computers, one simulation
- CPU Instruction pre-fetch (hardware thread(s))
- Visual Interface / Graphics cards
- Network cards