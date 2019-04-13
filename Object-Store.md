Found this great article on how to use the Direct Page register as a Frame Pointer.

http://6502org.wikidot.com/software-65816-parameters-on-stack

Using that and with object store in pages 2 and up, you never need to address memory in page zero saving have to constantly adjust the DBR register. Locals are stored on the stack and address direct page.

Of course this will require a bigger stack than the 256 byte on you get on the C64. In our VICE xscpu emulator, we'll grab the $c page for the stack. Of course we'll need to put it back when calling into the kernel.