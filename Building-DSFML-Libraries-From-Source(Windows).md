###This page isn't ready! Don't follow this tutorial yet!


In this tutorial, I'm going to go through the steps needed in order to compile a program that uses DSFML. I'm going to assume a couple of things in this tutorial, namely that you will be using DMD as your compiler and that you are not using an IDE.

Before we begin, you're going to need a couple of things. The first is the DMD compiler. If you don't have it, you can get it [here.](http://dlang.org/download.html) The second thing you'll need is a compiler that works with CMake. I will use GCC(MinGW) and Windows 7. 

Basic Info
---
There are two parts that make up DSFML as a whole, and I will do my best to clarify which one I am talking about as we go through this tutorial. There is the C/C++ portion of the binding, which I will refer to as DSFML-C(which is in essence a modified version of CSFML), and there is also the D portion of the binding that allows us to use the C portion within D code. I generally refer to the latter portion of the binding simply as DSFML. We will use DSFML-C source to build shared libraries that contain the SFML code, and we will use the D portion of DSFML to build static D libraries.

Step 1 - Downloading everything you need
---
We are going to be building DSFML-C first. We will need the following to build it.
+ C/C++ Compiler that works with CMake, as mentioned above.
+ [CMake](http://www.cmake.org/cmake/resources/software.html)
+ [DSFML-C Sources](https://github.com/Jebbs/DSFML-C)
+ For 32 bit DMD on Windows, you'll also need implib.exe which is included in the Digital Mars [Basic Untility Package](http://ftp.digitalmars.com/bup.zip)
+ [DSFML sources.](https://github.com/Jebbs/DSFML)

Step 2 - Building our shared libraries
---
In order to build our shared libraries properly, we'll need a static version of SFML to link against. While the SFML site does offer pre-built static libraries, the best thing to do is build SFML from source. SFML provides [a very good tutorial](http://www.sfml-dev.org/tutorials/2.0/compile-with-cmake.php) on using CMake to help with building the library.  

###*Notes:* DSFML currently is based on SFML 2.0.

You can find the sources for that [here](http://www.sfml-dev.org/download/sfml/2.0/SFML-2.0-sources.zip). Also, don't forget to specify that you want a static linkage to the Standard Libraries when using CMake. 

You should take a break from this tutorial to follow the SFML CMake tutorial and build your own static SFML libraries.



Assuming you have been able to build SFML, building DSFML-C should be a breeze. Before we build it, however, you need to make sure that CMake has the information it needs about SFML. The easiest way to do this is to copy the FindSFML.cmake file from "YourSFMLSourceDirectory\cmake\Modules\" to "WhereYourCMakeDirectoryIsLocated\CMake 2.8\share\cmake-2.8\Modules" (or what ever version of CMake you happen to be using). We already have the DSFML-C sources downloaded, so let's fire up CMake again.

Set up the source code and build directories, and set up your compiler just like when building SFML. Don't forget to select a static link to the Standard Libraries again! Pressing the Configure button should get everything going, and then CMake will say that it needs to know where the SFML include directory is, as well as the SFML static libraries. I'm assuming you are a competent person, but here's an example because I feel like this page needs some pictures.

![Finding Everything](http://i.imgur.com/mjPyWPQ.png)


### Building

Pressing configure again should cause CMake to be happy about the libraries, and it should also find libsndfile and OpenAL. That means we're ready to generate our make files! Press you some Generate button, and then go build your shared libraries. 

Congratulations! You now have shared libraries!

Step 2.5 - Creating Import Libraries
---
On 32 bit Windows, DMD needs proper import libraries to link to in order to make everything happy. We'll be using implib in order to make them(See Step 1 above). We will be running implib on each of our newly made dll's in order to create the right kind of import libraries DMD likes. For more information on implib, see [here](http://www.digitalmars.com/ctg/implib.html). I keep the same naming convention for the import libraries as the shared libraries on OSX and Linux so that linking is more or less the same, and this also works to help keep the names different between the import libraries and D static libraries if you happen to use those. The following are the command lines you can use for building each import library.

```
implib /s lib\dsfml-system.lib lib\dsfml-system-2.dll
implib /s lib\dsfml-network.lib lib\dsfml-network-2.dll
implib /s lib\dsfml-audio.lib lib\dsfml-audio-2.dll
implib /s lib\dsfml-window.lib lib\dsfml-window-2.dll
implib /s lib\dsfml-graphics.lib lib\dsfml-graphics-2.dll
```

I *strongly* suggest you use the same convention for the import library names that the shared libraries are named on Linux and OSX. That way, linking to "dsfml-xxx" links you to the correct shared library on every system.

Step 3 - Building D Static Libraries
---
###If you are using DUB to build your project, you can skip this step and continue with the [DUB tutorial](https://github.com/Jebbs/DSFML/wiki/Building-Your-First-DSFML-Program%28DUB%29)

The D static libraries contains the wrapper code that makes SFML usable with D. These are actually extremely easy to build as a build script is included with the sources named "build.d". Unfortunately, it currently only supports DMD. To run the build script, simply open up the command prompt, navigate to the DSFML directory, run "rdmd build.d", and it will auto build your D static libraries. In the future there will be more options when running the included build script. The naming convention used for the static libraries DSFML uses is dsfml-xxx-2.lib.

Now you are ready to [build your first DSFML program](https://github.com/Jebbs/DSFML/wiki/Building-Your-First-DSFML-Program%28Windows%29)!







