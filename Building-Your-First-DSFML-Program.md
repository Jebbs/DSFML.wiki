In this tutorial, I'm going to go through the steps needed in order to compile a program that uses DSFML. I'm going to assume a couple of things in this tutorial, namely that you will be using DMD as your compiler and that you are not using an IDE.

Before we begin, you're going to need a couple of things. The first is the DMD compiler. If you don't have it, you can get it [here.](http://dlang.org/download.html) The second thing you'll need is a compiler that works with CMake. I will use GCC.

Basic Info:
---

There are two parts that make up DSFML as a whole, and I will do my best to clarify which one I am talking about as we go through this tutorial. There is the C/C++ portion of the binding, which I will refer to as DSFML-C(which is in essence a modified version of CSFML), and there is also the D portion of the binding that allows us to use the C portion within D code. I generally refer to the latter portion of the binding simply as DSFML. We will use DSFML-C to build shared libraries that contain the SFML code, and we will use the D portion of DSFML to build static D libraries.

Step 1 - Downloading everything you need:
---
We are going to be building DSFML-C first. We will need the following to build it.
+ C/C++ Compiler that works with CMake, as mentioned above.
+ [CMake](http://www.cmake.org/cmake/resources/software.html)
+ [DSFML-C Sources](https://github.com/Jebbs/DSFML-C)
+ For 32 bit DMD on Windows, you'll also need implib.exe which is included in the Digital Mars [Basic Untility Package](http://ftp.digitalmars.com/bup.zip)

Building the D part of DSFML is much more simple. For now, we'll just download the [DSFML sources.](https://github.com/Jebbs/DSFML/tree/Experimental)

Step 2 - Building our shared libraries:
---
In order to build our shared libraries properly, we'll need a static version of SFML to link against. While the SFML site does offer pre-built static libraries, the best thing to do is build SFML from source. SFML provides [a very good tutorial](http://www.sfml-dev.org/tutorials/2.0/compile-with-cmake.php) using CMake to help with building the library. I suggest you take a break from this tutorial and to follow that one, and build static SFML libraries. 
*Notes:* Currently DSFML is based on SFML 2.0. You can find the sources for that [here](http://www.sfml-dev.org/download/sfml/2.0/SFML-2.0-sources.zip). Also, don't forget to specify that you want a static linkage to the Standard Libraries. 

*more to come!*