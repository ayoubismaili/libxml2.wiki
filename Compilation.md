# Compilation 

## Windows - VS2022

### For 32-bit
* Start the Developer Tools: 
`C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2022\Visual Studio Tools\VC\x86 Native Tools Command Prompt for VS 2022.lnk`
* Change directory: `cd .\win32`
* Make directory: `mkdir .\opt`
* Clean: `nmake -f .\Makefile.msvc clean`
* Configure: `cscript configure.js compiler=msvc iconv=no prefix=.\opt include=.\opt\include lib=.\opt\lib debug=no`
* Build: `nmake -f .\Makefile.msvc`


### For 64-bit
* Start the Developer Tools: 
`C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2022\Visual Studio Tools\VC\x64 Native Tools Command Prompt for VS 2022.lnk`
* Change directory: `cd .\win32`
* Make directory: `mkdir .\opt`
* Clean: `nmake -f .\Makefile.msvc clean`
* Configure: `cscript configure.js compiler=msvc iconv=no prefix=.\opt include=.\opt\include lib=.\opt\lib debug=no`
* Build: `nmake -f .\Makefile.msvc`

