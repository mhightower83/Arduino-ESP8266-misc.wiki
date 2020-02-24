# ASM Notes

The compiler only knows what you tell it about your inline assembly. What it knows is conveyed after the `:` markers.
* Tell it about the registers you use.
  * eg. `ASM VOLATILE ("movi a2, 0\n\tmovi a3, 0\n\t" ::: "a2", "a3");`
* Tell it if you call a function that might modify the scratch registers a2-a11. (TODO: confirm range)
  * eg `ASM VOLATILE ("callx0 %0\n\t" :: "r"(Cache_Read_Disable): "memory");`

The end of an assembly instruction can be terminated with a `;`, `\n`, or `\n\t`; however, when viewing the `.s` file created, it is easier to read if you use `\n\t`. The result is each line of assembly will be on a new line and tabbed over. With `;` it all appears on one line.