# Introduction
Two debug modes exist and cohabit; one comes from the Virtual Jaguar legacy and has been fairly modified from the original, it can be activated via -a or --alpine.  The second one is the new additional debugger activated via -d or --debugger.<br>
The user has to decide what debug mode to use; the emulator UI will adapt following the mode.

## Alpine mode
This mode has several features: Memory Browser, CPU Browser, OP Browser, 68K Listing Browser, and RISC Listing Browser.<br>
A Stack Browser has been added in this mode.

## Debugger mode
This mode include the Alpine mode features and additional ones: Exception Vector Table (68K), All Watch, Local, Call Stack, Heap Allocator, 4 memory (with extended feature).