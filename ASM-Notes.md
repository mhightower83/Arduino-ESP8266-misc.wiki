# ASM Notes

The compiler only knows what you tell it about your inline assembly. What it knows is conveyed after the `:` markers.
* Tell it about the registers you use.
  * eg. `ASM VOLATILE ("movi a2, 0\n\tmovi a3, 0\n\t" ::: "a2", "a3");`
* Tell it if you call a function that might modify the scratch registers a2-a11. (TODO: confirm range)
  * eg `ASM VOLATILE ("callx0 %0\n\t" :: "r"(Cache_Read_Disable): "memory");`

The end of an assembly instruction can be terminated with a `;`, `\n`, or `\n\t`; however, when viewing the `.s` file created, it is easier to read if you use `\n\t`. The result is each line of assembly will be on a new line and tabbed over. With `;` it all appears on one line.

# Register Usage
The ESP8266 uses Call0 ABI. This does not make use of register windows, relying instead on a fixed set of 16 registers without window rotation.
The Call0 ABI is more conventional and uses registers as follows:
* `a0      -` return address
* `a1      -` stack pointer (alias sp)
* `a2      -` first argument and result of call (in simple cases)
* `a3-a7   -` second through sixth arguments of call (in simple cases).
> Note that complex or large arguments are passed on the stack. Details are in the Xtensa Tools manuals.
* `a8-a11  -` scratch.
* `a12-a15 -` callee-save (a function must preserve these for its caller).

I am having trouble parsing this:
> On a FreeRTOS API call, callee-save registers are saved only when a task context switch occurs, and other registers are not saved at all (the caller does not expect them to be preserved). On an interrupt, callee-saved registers might only be saved and restored when a task context-switch occurs, but all other registers are always saved and restored. This is mostly taken from some [FreeTOS documentation found here](https://code.aliyun.com/alios-things/AliOS-Things/blob/6100a4068fcd6e05b80db95ed81253e44b70fd4d/platform/arch/xtensa/lx106/readme_xtensa.txt#L451-L466).

I find I am not believing what I think they are saying. From what I have seen with the gnu compiler output, I think this is the situation:

 1. ISR must save/restore all registers they use.
 1. Functions calling other functions or NON-OS APIs have the expectation that the callee-saved registers will be preserved.
 1. In a function call, registers `a2-a11` are not preserved. If registers `a0` and/or `a1` are altered they must be restored before return.

# ESP8266 Exceptions and Interrupts

Summary of some of the ESP8266 features:
 * `XEA2`, not `XEA1`.
 * Debug exception at level 2, in other words, some breakpoint support.
 * NMI support at level 3
 * Follow `__XTENSA_CALL0_ABI__` defines. There is no support for register windows.

A DoubleException can occur when already in an exception and a new one is generated. For example `syscall`. Ref [4.4.1.2 Exception Causes under the Exception Option](https://0x04.net/~mwk/doc/xtensa.pdf#page=109)

I am a little confused about `EXCM` and `INTLEVEL`. The description presented at [4.4.5.4 Checking for Interrupts](https://0x04.net/~mwk/doc/xtensa.pdf#page=133), indicates that `EXCM` will get set and `INTLEVEL` will rise to match the current interrupt event, thus blocking any future interrupts from that level while processing the current event. What is not clear to me is if we can receive another higher level interrupt while EXCM is still set.

Some of the source code out there shows setting `PS` to `0x33` and later doing an `xril 0` w/o clearing `EXCM`. This seems pointless if `EXCM` blocks all future interrupt while set. And, if it doesn't then we would have a _Double Exception_ if an `NMI`, etc. occurred.

References:
 * _Xtensa® Instruction Set Architecture (ISA) Reference Manual_