**Building the Solidity Code in Visual Studio**
Solidity Version: 4.0.19
Source code: Solidity Source Code
Platform: Windows and using Visual Studio 2017 to build the library
How to reproduce the issue
What was the result of the issue
What the expected behaviour is
Whether you clone from the library from Github or not, make sure you you install the dependencies from the command line using the cmake/install_deps.bat or cmake/install_deps.sh .
Issue: 
  Install_deps.sh does not run in CMD as expected 
  Install_deps.sh does not execute in Docker BASH shell either.
  Install_deps.bat does not execute in Windows CMD 
  What does work is the .bat in Docker BASH shell. Strange

Having downloaded the source code for Solidity, if you attempt to build the individula DLLs and modules separately, you get the error "Build_Info.h" not found . For example if you try to build SOLC application you get the above error
Basically you need to build the entire library using: 
 “cmake -G "Visual Studio 15 2017 Win64" CMakeLists.txt” at Command prompt using the CMakeLists.txt in the **root** of the Solidity library.
   The build was slow but mostly smooth. I got the message that "Cmd.exe Exited with code 1" . This is caused by commit_hash.txt not being present in the root directory of the library. Looked it up online and found a sample file on Github . It basically contains a string for encryption, it seems. This file need to be created for every build as it is not supposed to be on the repository in Guthub

