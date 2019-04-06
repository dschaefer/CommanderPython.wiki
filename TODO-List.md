* Memory management
  * malloc/free using page 2+
* Parse a string to produce bytecodes and literals
  * Need this to determine the layout of objects, especially code objects. Want to optimize for the parse.
* Bytecode interpreter
  * Definitely most compact to use bytecode instead of generating assembly.