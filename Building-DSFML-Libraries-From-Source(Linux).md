###This page may still be in the process of getting updates. Please [email](mailto:dehaan.jeremiah@gmail.com) me if you have issues.

Basic Info
---
There are two parts that make up DSFML as a whole, and I will do my best to clarify which one I am talking about as we go through this tutorial. There is the C/C++ portion of the binding, which I will refer to as DSFML-C(essentially a modified version of CSFML), and there is also the D portion of the binding that allows us to use the C/C++ portion within D code. I generally refer to the latter portion of the binding as DSFML since it is the part you will be interacting with. In this tutorial, we will use the DSFML-C source to build shared libraries that DSFML uses to run correctly.

###Please try to avoid directories that have spaces when it comes to the shared libraries. There has been reported issues regarding this. 

Step 1 - Downloading everything you need
---
We will need the following to build DSFML-C shared libraries.
+ C/C++ Compiler that works with CMake, as mentioned above.
+ [CMake](http://www.cmake.org/cmake/resources/software.html)
+ [DSFML-C Sources](https://github.com/Jebbs/DSFML-C)
+ For 32 bit DMD on Windows, you'll also need implib which is included in the Digital Mars [Basic Untility Package](http://ftp.digitalmars.com/bup.zip)

Step 2 - Building static SFML libraries
---
In order to build our shared libraries properly, we'll need a static version of SFML to link against. While the SFML site does offer pre-built static libraries, to assure compiler compatibility the best thing to do is build SFML from source. SFML provides [a very good tutorial](http://www.sfml-dev.org/tutorials/2.0/compile-with-cmake.php) on using CMake to help with building the library.  

###*Notes:* DSFML currently is based on SFML 2.0.

You can find the sources for that [here](http://www.sfml-dev.org/download/sfml/2.0/SFML-2.0-sources.zip). 

You should take a break from this tutorial to follow the SFML CMake tutorial and build your own static SFML libraries. Don't forget to specify that you want a static linkage to the Standard Libraries when using CMake.

Step 3 - Building DSFML shared libraries
---
After you have been able to build SFML, building DSFML-C should be a breeze. Before we build it, however, you need to make sure that CMake has the information it needs about SFML. The easiest way to do this is to copy the FindSFML.cmake file from "YourSFMLSourceDirectory\cmake\Modules\" to "C:\Program Files (x86)\CMake 2.8\share\cmake-2.8\Modules" (or what ever version of CMake you happen to be using). We already have the DSFML-C sources downloaded, so let's fire up CMake again.

Set up the source code and build directories, and set up your compiler just like when building SFML. Don't forget to select a static link to the Standard Libraries again! Pressing the Configure button should get everything going, and then CMake will say that it needs to know where the SFML include directory is, as well as the SFML static libraries. I'm assuming you are a competent person, but here's an example because I feel like this page needs some pictures.

![Finding Everything](http://i.imgur.com/mjPyWPQ.png)


### Building

Pressing configure again should cause CMake to be happy about the libraries, and it should also find libsndfile and OpenAL. That means we're ready to generate our make files! Press you some Generate button, and then go build your shared libraries. 

Congratulations! You now have shared libraries!

Step 3.5 - Creating Import Libraries
---
On 32 bit Windows, DMD needs proper import libraries to link to in order to make everything happy. We'll be using implib in order to make them(See Step 1 above). We will be running implib on each of our newly made dll's in order to create the right kind of import libraries DMD likes. For more information on implib, see [here](http://www.digitalmars.com/ctg/implib.html). I keep the same naming convention for the import libraries as the shared libraries on OSX and Linux so that linking is more or less the same between OS's. If you open a command prompt, change directory to where your shared libraries are, and you can use the following are the command lines for building each import library.

```
implib /s lib\dsfml-system.lib lib\dsfml-system-2.dll
implib /s lib\dsfml-network.lib lib\dsfml-network-2.dll
implib /s lib\dsfml-audio.lib lib\dsfml-audio-2.dll
implib /s lib\dsfml-window.lib lib\dsfml-window-2.dll
implib /s lib\dsfml-graphics.lib lib\dsfml-graphics-2.dll
```
###If you are using the VS compiler, delete the existing .lib files first!

I *strongly* suggest you use the same convention for the import library names that the shared libraries are named on Linux and OSX. That way, linking to "dsfml-xxx" links you to the correct shared library on every system.

What now?
---
Now it's time to build your very first DSFML program!

If you plan on building your DSFML programs with DUB, then you can follow [this tutorial](https://github.com/Jebbs/DSFML/wiki/Building-Your-First-DSFML-Program%28DUB%29).

Other wise, you might want to look at [this tutorial](https://github.com/Jebbs/DSFML/wiki/Building-Your-First-DSFML-Program%28Windows%29) which goes over building via the command line.

