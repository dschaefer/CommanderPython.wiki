Welcome to the CommanderPython wiki!

We are building a Python run-time for the upcoming Commander X16. It's built for the 65816 CPU to fit in 1 MB RAM that runs at about 20 MHz. To make it optimal, it is written in assembly language.

I had looked at the various exiting Python implementations, CPython and MicroPython, but they are really built for even beefier machines than this.

To start, until the X16 emulator becomes available, and maybe for a while after, we are targeting VICE's SuperCPU emulator. It is pretty close in configuration to the X16.

Here are a few links I've found in invaluable on this journey.

* https://wiki.nesdev.com/w/images/7/76/Programmanual.pdf
* http://6502org.wikidot.com/software-65816-parameters-on-stack
* https://www.atarimagazines.com/compute/issue40/cracking_the_kernal.php
* http://codebase64.org/doku.php?id=start