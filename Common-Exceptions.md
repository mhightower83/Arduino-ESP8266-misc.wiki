# Exception 0
"IllegalInstructionCause - Illegal Instruction" - Behind that description, there are a few possibilities. This commonly happens when the processor tries to execute code that is zeros. There are a few senarios that cause this:
1. Instruction `ill` used to force an Exception 0. As expected its value is 0x000000.

1. An interrupt service routine or its call tree is in ICACHE address space. Its address should starts with `0x4010xxxx` or `0x4000xxxx`(Boot ROM range). If the function reported in the decode starts with `0x402xxxxx`, it is executing from instruction cache/flash. Use the `IRAM_ATTR` macro on the functions that require access from an ISR context.

1. Beware when using C++ Templates. This use is complicated by the compiler not passing the `IRAM_ATTR` attribute forward.

1. `inline` is a suggestion to the compiler. The compiler could keep the inline function as a unique function or split between inlining and calling a unique function. When it matters use `inline __attribute__((__always_inline__))`.

1. something about class operators

1. The safest path is to avoid C++ classes for ISRs. And avoid class instantiation inside an ISR.    

There may be other rare situations; however, #1 is the most common. Best practice keep your ISR as short and simple as possible. Allocate any DRAM needed outside the routine and defer more detailed processing to the main loop.

## Why do ISRs need to be in IRAM?
The first immediate answer you might think is "to keep execution fast", while true it is not the main reason on the ESP8266. The ESP8266 has three places for executing code ROM, IRAM, and ICACHE (instruction cache).

The ICACHE is populated by using the SPI0 bus to read from Flash memory. When executing from ICACHE, the instruction cache has to own access to Flash memory during this time to satisfy cache misses during execution. For other Flash read/write operations to occur, the ICACHE must give up access for a while. While offline, any attempt to access instructions in the ICACHE address range read as zero. When an interrupt occurs, this can be a problem for an ISR or its call tree not in IRAM.

The size of the ICACHE, compiler optimization, code restructuring, execution order, and more are factors that can effect the contents of the ICACHE at any given moment.

# Exception 3
"LoadStoreErrorCause - Processor internal physical address or data error during instruction fetch" - Register `EXCVADDR` will have the pointer address attempting the load or store operation. And, register `EPC1` will have the code address performing the access. The storage must be accessed as aligned 32-bit data elements. Access 8 or 16 bit elements can cause this exception. Unaligned access would fail with [Exception 9](#exception-9).

1. This exception is common when incorrectly accessing [PROGMEM](PROGMEM.rst) storage. To access PROGMEM you need to use the supporting APIs.

# Exception 9
"LoadStoreAlignmentCause - Load or store to an unaligned address" - Register `EXCVADDR` will have the pointer address attempting the load or store operation. And, register `EPC1` will have the code address performing the access. A common example is a 16-bit value being addressed at an odd address. Or a 32-bit value split across two 16-bit address slots.

1. Can be caused by incorrectly accessing [PROGMEM](PROGMEM.rst) storage. To access PROGMEM you need to use the supporting APIs.

1. To say bad data pointer would be obvious. A common scenario is to use pointers from a block of allocated memory that was previously freed. The freed allocation is reallocated and the pointer overwritten. Zero your references to freed memory to accelerate this error discovery.

# Exception 20
"InstFetchProhibitedCause - An instruction fetch referenced a page mapped with an attribute that does not permit instruction fetch" Attempting to execute code at an address that is not instruction memory. Register `EXCVADDR` will have the invalid execution address. And, register `EPC1` will have the code address accessing.

1. Calling a NULL callback function.

1. A callback function address stored in a block of allocated memory that was previously freed. The freed allocation reallocated and the value overwritten.

1. A weak function declared, but no function was defined in the build.

1. When interrupts are disabled, this exception becomes a HWDT Reset. ??Why??

# Exception 28
"LoadProhibitedCause - A load referenced a page mapped with an attribute that does not permit loads" - Memory read with an invalid address. For us, these are commonly memory address ranges without any memory behind them on the SoC. Register `EXCVADDR` will have the invalid pointer address used in the load operation. And register `EPC1` will have the code address performing the access.

1. Reading memory with a NULL or uninitialized pointer with an invalid address value.

1. When out of memory (OOM), malloc returns a NULL pointer. Be sure to verify success after malloc.

1. A common scenario reference pointers from a previously freed heap allocation. The pointers overwritten after the reallocation of the block. To accelerate error discovery, zero pointers to freed heap allocations.

# Exception 29
"StoreProhibitedCause - A store referenced a page mapped with an attribute that does not permit stores" - Memory writes to an invalid address. For us, these are commonly memory address ranges without any memory behind them on the SoC. Register `EXCVADDR` will have the invalid pointer address attempting the store operation. And register `EPC1` will have the code address performing the access.

1. Writing memory with a NULL or uninitialized pointer with an invalid address value.

1. When out of memory (OOM), malloc returns a NULL pointer. Be sure to verify success after malloc.

1. A common scenario reference pointers from a previously freed heap allocation. The pointers overwritten after the reallocation of the block. To accelerate error discovery, zero pointers to freed heap allocations.
