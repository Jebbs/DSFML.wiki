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

Building the D part of DSFML is much more simple. For now, we'll just download the [DSFML sources.](https://github.com/Jebbs/DSFML)

Step 2 - Building our shared libraries
---
In order to build our shared libraries properly, we'll need a static version of SFML to link against. While the SFML site does offer pre-built static libraries, the best thing to do is build SFML from source. SFML provides [a very good tutorial](http://www.sfml-dev.org/tutorials/2.0/compile-with-cmake.php) on using CMake to help with building the library. I suggest you take a break from this tutorial and to follow that one, and build your own static SFML libraries. 

*Notes:* Currently DSFML is based on SFML 2.0. You can find the sources for that [here](http://www.sfml-dev.org/download/sfml/2.0/SFML-2.0-sources.zip). Also, don't forget to specify that you want a static linkage to the Standard Libraries when using CMake. 

Assuming you have been able to build SFML, building DSFML-C should be a breeze. Before we build it, however, you need to make sure that CMake has the information it needs about SFML. The easiest way to do this is to copy the FindSFML.cmake file from "YourSFMLSourceDirectory\cmake\Modules\" to "WhereYourCMakeDirectoryIsLocated\CMake 2.8\share\cmake-2.8\Modules" (or what ever version of CMake you happen to be using). We already have the DSFML-C sources downloaded, so let's fire up CMake again.

Set up the source code and build directories, and set up your compiler just like when building SFML. Don't forget to select a static link to the Standard Libraries again! Pressing the Configure button should get everything going, and then CMake will say that it needs to know where the SFML include directory is, as well as the SFML static libraries. I'm assuming you are a competent person, but here's an example because I feel like this page needs some pictures.

![Finding Everything](http://i.imgur.com/mjPyWPQ.png)

### Mac OS X
If you're building DSFML-C on a Mac, you need to tell CMake where to find all the Frameworks and libraries required. Here's a list of the Frameworks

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

*Note*: Not all of these may be required. This is what worked for me as of 11/10/13.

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

Step 2.5 - Creating Import Libraries(32 bit Windows Only)
---
On 32 bit Windows, DMD needs proper import libraries to link to in order to make everything happy. We'll be using implib in order to make them(See Step 1 above). We will be running implib on each of our newly made dll's in order to create the right kind of import libraries DMD likes. I keep the same naming convention for the import libraries as the shared libraries on OSX and Linux so that linking is more or less the same, and this also works to help keep the names different between the import libraries and D static libraries. The following are the command lines you can use for building each import library.
```
implib /s lib\dsfml-system.lib lib\dsfml-system-2.dll
implib /s lib\dsfml-network.lib lib\dsfml-network-2.dll
implib /s lib\dsfml-audio.lib lib\dsfml-audio-2.dll
implib /s lib\dsfml-window.lib lib\dsfml-window-2.dll
implib /s lib\dsfml-graphics.lib lib\dsfml-graphics-2.dll
```

I *strongly* suggest you use the same convention for the import library names so that whether you're on OSX, Windows, or Linux, linking to "dsfml-xxx" links you to the correct shared library.

Step 3 - Building D Static Libraries
---
The D static libraries contains the actual code that makes SFML usable with D. These are actually extremely easy to build as a build script is included with the sources named "build.d". Unfortunately, it currently only supports DMD. To run the build script, simply open up a shell, navigate to the DSFML directory, run "rdmd build.d", and it will auto build your D static libraries. In the future there will be more options when running the included build script. The naming convention used for the static libraries DSFML uses are libdsfml-xxx-2.a and dsfml-xxx-2.lib respectively.

Step 4 - Compiling a basic D program
---

Now that we have our shared and static libraries, the rest should be a snap. Let's go ahead and write some code that uses DSFML to make a window and draw some stuff!

Let's look at the following code:
```
module main;

import dsfml.graphics;

void main(string[] args)
{
	auto window = new RenderWindow(VideoMode(800,600),"Hello DSFML!");

	auto head = new CircleShape(100);
	head.fillColor = Color.Green;
	head.position = Vector2f(300,100);

	auto leftEye = new CircleShape(10);
	leftEye.fillColor = Color.Blue;
	leftEye.position = Vector2f(350,150);

	auto rightEye = new CircleShape(10);
	rightEye.fillColor = Color.Blue;
	rightEye.position = Vector2f(430,150);

	auto smile = new CircleShape(30);
	smile.fillColor = Color.Red;
	smile.position = Vector2f(368,200);

	auto smileCover = new RectangleShape(Vector2f(60,30));
	smileCover.fillColor = Color.Green;
	smileCover.position = Vector2f(368,200);

	while (window.isOpen())
	{
		Event event;

		while(window.pollEvent(event))
		{
			if(event.type == event.EventType.Closed)
			{
				window.close();
			}
		}

		window.clear();

		window.draw(head);
		window.draw(leftEye);
		window.draw(rightEye);
		window.draw(smile);
		window.draw(smileCover);

		window.display();
	}
}
```

This code opens a window, and draws a nice smiling face to greet you into a world of multimedia programming with DSFML! 

### Windows

We need to build it first, so let get our command line set up. I'll be doing it on Windows, but it should be more or less the same on all platforms.

*Notes:* In the command line below, "DSFML\scr\" will be the directory where the D source files are located, "DSFML\lib\" is the directory where the D static libraries are located, and "DSFMLC\lib\" is the directory where the  C/C++ shared/import libraries are located.

```
dmd main.d dsfml-system.lib dsfml-window.lib dsfml-graphics.lib dsfml-system-2.lib dsfml-window-2.lib dsfml-graphics-2.lib -IDSFML\scr\ -L+DSFMLC\lib\ -L+DSFML\lib\
```

Using this command line, and assuming all of your directories are right, your code should have no problems compiling. Make sure that your program can find the shared libraries when you run it.

### Mac OS X

-To build on Mac, you need to do a little bit more work. For some reason, at the time of writing, the `dmd` command requires full paths to the static `libdsfml-xxx.a` libraries.
-
-You also have to pass the correct pathing to the `dsfml-xxx.2.dylib` files.
-
-```
-dmd main.d /Your/Path/To/DFSFML-Source/lib/libdsfml-system.a /Your/Path/To/DFSFML-Source/lib/libdsfml-window.a /Your/Path/To/DFSFML-Source/lib/libdsfml-graphics.a -I/Your/Path/To/DFSFML-Source/src/ -L-L/Your/Path/To/DFSFML-C-Build/lib/ -L-ldsfml-system.2 -L-ldsfml-window.2 -L-ldsfml-graphics.2 -L-ldsfml-system -L-ldsfml-window -L-ldsfml-graphics -g
-```  

After running your program, `./main` you'll probably get:

```bash
$ ./main 
dyld: Library not loaded: libdsfml-system.2.dylib
  Referenced from: ./main
  Reason: image not found
```

There are two ways to fix this. One, you can modify the executable so to tell it how to find the libraries. To do this, follow the instructions on `otool` and `install_name_tool` found [here](http://stackoverflow.com/questions/17703510/dyld-library-not-loaded-reason-image-not-loaded).

The other option (arguably better?) is to copy the `.dylib` files to the current directory of the executable:

```
cp /Your/Path/To/DFSFML-C-Build/*.dylib ./
```

### Output

Look at him smile!

![Happy to see you!](http://i.imgur.com/hbt1IBH.png)

That should take care of the basics! Look out for more tutorials on all aspects of DSFML in the future!