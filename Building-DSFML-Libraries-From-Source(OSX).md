###This page is largely untested and may be in need of updating. Please [email](mailto:dehaan.jeremiah@gmail.com) me if you have issues.

Basic Info
---
There are two parts that make up DSFML as a whole, and I will do my best to clarify which one I am talking about as we go through this tutorial. There is the C/C++ portion of the binding, which I will refer to as DSFML-C(essentially a modified version of CSFML), and there is also the D portion of the binding that allows us to use the C/C++ portion within D code. I generally refer to the latter portion of the binding as DSFML since it is the part you will be interacting with. In this tutorial, we will use the DSFML-C source to build shared libraries that DSFML uses to run correctly.


Step 1 - Downloading everything you need
---
We will need the following to build DSFML-C shared libraries.
+ C/C++ Compiler that works with CMake, as mentioned above.
+ [CMake](http://www.cmake.org/cmake/resources/software.html)(I use the GUI version)
+ [DSFML-C Sources](https://github.com/Jebbs/DSFML-C)

Step 2 - Building static SFML libraries
---
In order to build our shared libraries properly, we'll need a static version of SFML to link against. While the SFML site does offer pre-built static libraries, to assure compiler compatibility the best thing to do is build SFML from source. SFML provides [a very good tutorial](http://www.sfml-dev.org/tutorials/2.0/compile-with-cmake.php) on using CMake to help with building the library.  

###*Notes:* DSFML currently is based on SFML 2.0.

You can find the sources for that [here](http://www.sfml-dev.org/download/sfml/2.0/SFML-2.0-sources.zip). 

You should take a break from this tutorial to follow the SFML CMake tutorial and build your own static SFML libraries. 

###You will need to build the SFML static libs with the -fPIC switch to correctly build DSFML shared libraries

Step 3 - Building DSFML shared libraries
---
After you have been able to build SFML, building DSFML-C should be a breeze. Before we build it, however, you need to make sure that CMake has the information it needs about SFML. The easiest way to do this is to copy the FindSFML.cmake file from "YourSFMLSourceDirectory/cmake/Modules" to "/usr/share/cmake-2.8/Modules" (or what ever version of CMake you happen to be using). We already have the DSFML-C sources downloaded, so let's fire up CMake again.

###Do not use the -fPIC switch when building the DSFML shared libraries

Set up the source code and build directories, and set up your compiler just like when building SFML. Don't forget to select a static link to the Standard Libraries again! Pressing the Configure button should get everything going, and then CMake will say that it needs to know where the SFML include directory is, as well as the SFML static libraries. Let the system know the locations of these and you're almost there.

You'll also need to tell CMake where to find all the Frameworks and libraries required. Here's a list of the Frameworks

```
CoreAudio
OpenAL
CoreFoundation
ApplicationServices
OpenGL
IOKit
CoreServices
Cocoa
Carbon
```

*Note*: Not all of these may be required. This is what worked for a user as of 11/10/13.

You also need to find the right libraries (`glew`, `jpeg`, `sndfile` and `freetype`):

```
-L/Path/To/Your/SFML/Source/extlibs/libs-osx/lib -lglew -ljpeg  -F/Path/To/Your/SFML/Source/extlibs/libs-osx/Frameworks/ -framework sndfile -framework freetype
```

All of this needs to be added to `CMAKE_SHARED_LINKER_FLAGS`:

```
-framework CoreAudio -framework OpenAL -framework CoreFoundation -framework ApplicationServices -framework OpenGL -framework IOKit -framework CoreServices -framework Cocoa -framework Carbon -L/Path/To/Your/SFML/Source/extlibs/libs-osx/lib -lglew -ljpeg  -F/Path/To/Your/SFML/Source/extlibs/libs-osx/Frameworks/ -framework sndfile -framework freetype
```

### Building

Pressing configure again should cause CMake to be happy about the libraries, and it should also find libsndfile and OpenAL. That means we're ready to generate our make files! Press you some Generate button, and then go build your shared libraries. 

Congratulations! You now have shared libraries!

What now?
---
Now it's time to build your very first DSFML program!

If you plan on building your DSFML programs with DUB, then you can follow [this tutorial](https://github.com/Jebbs/DSFML/wiki/Building-Your-First-DSFML-Program%28DUB%29).

Other wise, you might want to look at [this tutorial](https://github.com/Jebbs/DSFML/wiki/Building-Your-First-DSFML-Program%28Windows%29) which goes over building via the command line.

