**Welcome to the reverse project wiki!**

Howto
=====

* [Create a switch-jumptable ?](jumptable)
* [Read a MIPS binary ?](mips)

Hacks
=====

* [Source code structure](src_code_structure)
* [Add a support for a new architecture](new_architecture)

TODO
====

Stack :  
* stack variables referenced with rsp (not rbp)
* detect if rbp/rsp is modified in the function
* stack variables for MIPS and ARM
* check if a stack variable already exists before renaming it
* re-add canary detection

Analyzer : 
* detect syscalls during the analysis not at the decompilation
* run the analyzer on data set as "offset" (detect if it's code or not)
* read the entire memory and detect functions
* improve analyzer performances
* MIPS: follow `jalr $t9`

Visual : 
* better printing of PE imports
* reload automatically if the analyzer has modified the content in visual
* search text/binary

Features : 
* elf segments
* multi-lines comments
* arrays
* vtables
* structure, enum
* Mach-o
* IDA-like memory bar (in gtk/qt ?)
