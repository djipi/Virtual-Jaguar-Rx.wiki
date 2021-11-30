Main focus for the Rx version is Windows 64 bits with Visual Studio 2017 support.
However the makefile and his dependency are kept in shape, so in theory other platforms already supported by Virtual Jaguar should be fine.

# Linux
Run "make -f jaguarcore.mak"<br>
Run "qmake virtualjaguar.pro" to generate the Makefile<br>
Run "make -f Makefile"

# MSYS2/MinGW64
Please use the Makefile provided<br>
Run "make -f Makefile"

# Windows
## Visual Studio
Handle only the 64 bits version of the emulator.<br>
Visual Studio Project needs to be adapted for your directory structures, both for include and lib paths.
### Visual Studio 2017
Currently supported
### Visual Studio 2015
No longer supported and has been removed.