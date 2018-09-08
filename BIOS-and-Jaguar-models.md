There is a configuration tab to select the Jaguar model and BIOS to be used.<br>
It is possible to reverse code to the original BIOS selection by undefine NEWMODELSBIOSHANDLER in jaguar.cpp and configdialog.h

# Jaguar model
Possible to select either K or M model, the emulator doesn't make the  distinction but the selection can allow future usage.<br>
In the original code, the M model was hard-coded in the registry and also used to select the BIOS.

# BIOS
Possible to select either retail or development BIOS.<br>
In the original code, the BIOS selection was hard-coded but user was able to turn off/on the BIOS usage; it will select the development or retail mode depend on the Alpine mode usage.<br>
The CD BIOS selection is still hard-coded.<br>
The BIOS binaries are already included in the emulator.<br>