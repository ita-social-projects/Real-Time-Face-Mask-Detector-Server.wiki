To buid:

EncryptDectypt:
1. buid 'cryptlip'
   1.1. In cryptlib->properties->c/c++->CodeGeneration->Runtime Library = ... debug DLL
TCPClientUI:
1. properties->Qt Project Settings -> Qt Instalation= msvc2019_64
2. linker->general Add Library Directories = ...opencv\build\x64\vc15\lib; (Qt version folder)\msvc2019_64\lib;$(AdditionalIncludeDirectories)

To run
Put in the folder with .exe files: sqlapi.dll, opencv_world450d.dll
