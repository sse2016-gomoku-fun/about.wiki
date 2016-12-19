# Compiler Server

CPU: Intel Xeon E5-2440 2.4GHz * 2

Memory: 4.00 GB

OS: Windows 7 Service Pack 1 x64

| Compiler Id | Compiler Name | IDE Name | IDE Mode | Command Line |
|-------------|---------------|----------|----------|--------------|
| gcc51c11    | TDM-GCC 5.1.0 | -- | -- | `gcc -O2 -s -Wall -o foo.exe foo.c -lm -Wl,--stack=134217728 -std=c11` |
| gcc49 | TDM-GCC 4.9.2 | Dev C++ | Release, 32-Bit | `gcc -O2 -s -Wall -o foo.exe foo.c -lm -Wl,--stack=134217728` |
| gcc49c11 | TDM-GCC 4.9.2 | -- | -- | `gcc -O2 -s -Wall -o foo.exe foo.c -lm -Wl,--stack=134217728 -std=c11` |
| msvc2015 | Visual C++ 2015 | Visual Studio 2015 | Release, x86 | `cl /GS /GL /analyze- /W3 /Gy /Zc:wchar_t /Gm- /O2 /Zc:inline /fp:precise /D "WIN32" /D "NDEBUG" /D "_CONSOLE" /WX- /Zc:forScope /Gd /Oy- /Oi /MD /EHsc /nologo foo.c` |
| clang37 | Apple clang 3.7.0 | Xcode 7.0+ | Release, i386 | `clang -O2 -Wall -o foo.exe foo.c -std=c11 -target i386-pc-win32` |
| clang38 | Apple clang 3.8.0 | Xcode 7.3+ | Release, i386 | `clang -O2 -Wall -o foo.exe foo.c -std=c11 -target i386-pc-win32` |
| clang39 | Apple clang 3.9.0 | Xcode 8.0+ | Release, i386 | `clang -O2 -Wall -o foo.exe foo.c -std=c11 -target i386-pc-win32` |

# Match Server

CPU: Intel Xeon E5-2440 2.4GHz * 16

Memory: 20.00 GB

OS: Windows 7 Service Pack 1 x64
