**Welcome to the PLASMA disassembler wiki!**

Howto
=====

* [Create a switch-jumptable](jumptable)
* [Read a MIPS binary](mips)

Hacks
=====

* [Source code structure](src_code_structure)
* [Add a support for a new architecture](new_architecture)
* [Use the Python API](api)

TODO
====

* make plasma pip-installable issue #60

Stack : 
* issue #62
* stack variables for ARM
* check if a stack variable already exists before renaming it
* re-add canary detection

Analyzer : 
* unicode strings
* function detection : actually it checks first if the prolog is known, otherwise nothing is done. But if the function is in a code section we should analyze the function.
* improve analyzer performances : 
  * write the analyzer in C
  * memoryview or c_types : a disassembling is done on a block which is every time copied. It requires to modify the capstone api
* mips: detect end of functions : imports have no "jr $ra"
* detect syscalls during the analysis, not at the decompilation

Visual : 
* better printing of PE imports
* reload automatically if the analyzer has modified the content in visual

Features : 
* multi-lines comments
* arrays
* vtables
* structure, enum
* Mach-o
* IDA-like memory bar (in gtk/qt ?)
* text search ? will be unfortunately inefficient, it requires to disassemble all the binary