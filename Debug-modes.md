Two debug modes exist and cohabit; one comes from the Virtual Jaguar legacy and has been fairly modified from the original, it can be activated via -a or --alpine.  The second one is the new additional debugger activated via -D or --debugger.<br>
The user has to decide what debug mode to use; the emulator UI will adapt following the mode.

# Alpine mode
This mode has several features
1. Memory Browser
2. CPU Browser (M68K, GPU and DSP)<br>
This feature has a breakpoint allowance
3. OP Browser
4. M68K Listing Browser
5. RISC Listing Browser
6. Stack Browser<br>
This feature is available since the Rx version
7. HW registers browser<br>
This feature is available since the Rx version and display only the blitter

# Debugger mode
This mode includes the Alpine mode features and additional ones
1. All Watch variables
2. Breakpoints for M68K functions<br>
Include delete and disable breakpoints
3. Call Stack
4. Exception Vector Table (M68K)
5. Heap Allocator
6. Locals variables
7. Memory windows (with an extended feature)
8. Restart of the code
9. Save memory dump
10. View of the current M68K, GPU and DSP code in separate tabs<br>
M68K assembly code tracing (step in and step over)
11. View cartridge directory and files