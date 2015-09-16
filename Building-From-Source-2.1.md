Make sure you have:

your d compiler of choice
git
cmake
sfml dependencies (linux only)

*This tutorial assumes that git and cmake are installed so that you can use them from your terminal of choice*

The DSFML project actually comes in two parts. DSFMLC is a library that wraps SFML in a C calling convention, and DSFML wraps the calls to the C code in D for more idiomatic usage. In order to use DSFML you will need both.

-Building DSFMLC

As DSFML needs DSFMLC to work, we'll build that first. DSFMLC uses CMake in order to configure and generate make files. For a more in depth look on using CMake with DSFMLC, you can look at SFML's CMake tutorial as they are nearly identical.

*Note: The following builds the 2.1 version specifically. If you want to build git HEAD, just use git clone https://github.com/Jebbs/DSFMLC.git*


-Windows

On Windows you can use either VC or MinGW as your compiler. You can also use VC to generate 64 bit libraries. DSFMLC also includes implib for easy usage. Also be aware that DSFMLC links the standard library into the the compiled .dll's. 

Here are what I assume will be the three most common set ups:

VC 32bit with implib:
"C:\Program Files (x86)\Microsoft Visual Studio 14\VC\vcvarsall x86"
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFMLC.git
cd DSFMLC
cmake -G"NMake Makefiles" .
nmake
implib

VC 64bit
"C:\Program Files (x86)\Microsoft Visual Studio 14\VC\vcvarsall x86_amd64"
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFMLC.git
cd DSFMLC
cmake -G"NMake Makefiles" .
nmake

MingW 32bit with implib
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFMLC.git
cd DSFMLC
cmake -G"MinGW Makefiles" .
mingw32-make
implib


-Linux and OS X

Linux and OS X are much easier since we don't really have to worry about different compilers.

git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFMLC.git
cd DSFMLC
cmake .
make


-Building DSFML

DSFML comes with a build script that makes it simple to build itself for dmd, gdc, and ldc.

DMD 32 bit
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFML.git
cd DSFML
rdmd build -m32

DMD 64 bit
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFML.git
cd DSFML
rdmd build -m64

GDC 32 bit
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFML.git
cd DSFML
rdmd build -gdc -m32

GDC 64 bit
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFML.git
cd DSFML
rdmd build -gdc -m64

LDC 32 bit
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFML.git
cd DSFML
rdmd build -ldc -m32

LDC 64 bit
git clone -b 2.1 --depth 1 https://github.com/Jebbs/DSFML.git
cd DSFML
rdmd build -ldc -m64


-Finished!

That is it! You now have shared libraries/dlls ready to go.

