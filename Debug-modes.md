Two debug modes exist and cohabit; one comes from the Virtual Jaguar legacy and has been fairly modified from the original, it can be activated via -a or --alpine.  The second one is the new additional debugger activated via -d or --debugger.<br>
The user has to decide what debug mode to use; the emulator UI will adapt following the mode.

# Alpine mode
This mode has several features
1. Memory Browser
2. CPU Browser (68K, GPU and DSP)<br>
This feature has a breakpoint allowance
3. OP Browser
4. 68K Listing Browser
5. RISC Listing Browser.
6. Stack Browser<br>
This feature is available since the Rx version

# Debugger mode
This mode includes the Alpine mode features and additional ones
1. Exception Vector Table (68K)
2. All Watch variables
3. Local variables
4. Call Stack
5. Heap Allocator
6. 4 memory windows (with an extended feature).<br>
7. 68K assembly code tracing (step in and over), and view of the current DSP/GPU code, in separate tabs.
8. Restart