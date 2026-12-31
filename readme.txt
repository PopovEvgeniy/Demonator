                       Demonator
                          
                       Version 1.1.1

            DemonStar resource extraction tool by Popov Evgeniy Alekseyevich

The program description.

Demonstar is a cool scroll shooter. This game stores the resources in GLB pseudo-archives.
Do you want to extract the files from these pseudo-archives? You can use my software to do it.
This program takes a target file name and an output path as the command-line arguments.
Always add a directory separator (\ or /) at the end of the output path.

Exit codes.

0: The operation was successfully completed.
1: The output path is empty.
2: The input file name is empty.
3: The output file name is empty.
4: Can't open the input file.
5: Can't create the output file.
6: Can't close the output file correctly.
7: Can't read data!
8: Can't write data!
9: Can't jump to the target offset.
10: Can't allocate memory.
11: The invalid format.
12: The command-line arguments are invalid!

License.

This program is distributed under the GNU GENERAL PUBLIC LICENSE (version 2 or later) terms.

The source code.

The source code was compiled under Open Watcom.
But you can compile it with any modern C compiler.
The source code can be compiled for a wide range of operating systems, but you need to create a makefile or a build script by yourself.
I provide only two things: the binary file for Windows and the makefile for Linux.

Install and uninstall under Linux.

Follow these steps:

1. Extract the content of the source code archive.
2. Open a terminal and go to the source code directory.
3.
Run as root to install: make install
Run as root to uninstall: make uninstall

Version history.

0.1: The initial version.
0.2-0.4: The small changes.
0.5: The small bug has been fixed.
0.6-0.8.3: The small changes.
0.8.3.1-0.8.3.2: The makefile has been updated.
0.8.3.3: The documentation has been updated.
0.8.4-0.8.9: The small changes.
0.9: Visual C++ support has been improved.
0.9.0.1: The documentation has been updated.
0.9.1: The small changes.
0.9.1.1-0.9.1.2: The documentation has been updated.
0.9.2: The source code was recompiled under Tiny C Compiler.
0.9.3: The small changes.
0.9.3.1: The documentation has been updated.
0.9.4: The small changes.
0.9.4.1: The documentation has been updated.
0.9.5: The extraction process has been improved.
0.9.6-0.9.9: The small changes.
1.0: The file processing has been improved.
1.0.1-1.0.5: The small changes.
1.0.6-1.0.7: The file processing has been improved.
1.0.8-1.0.9: The small changes.
1.0.9.1: The documentation has been updated.
1.1: The file processing has been improved.
1.1.1: The small changes.