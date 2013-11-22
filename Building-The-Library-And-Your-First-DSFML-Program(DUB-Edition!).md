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

Step 3 - Setting up your DUB application
---
Just like with any new DUB built application, we'll get it initialized. Go to the folder of your choosing, open a terminal, and type(for this exercise) ```dub init dsfml-dubtest```. This will create a new directory with our new dub project set up for us.


Next we'll need to set up the package.json. For that, all we'll need to do is add the dsfml graphics package in the dependency list and add the location to the DSFML-C shared libraries(Linix/OSX) or import libraries(Windows) are located to the linker list.

My json file looks like this:

```
{
	"name": "dsfml-dubtest",
	"description": "A minimal D application.",
	"copyright": "Copyright © 2013, Jeremy",
	"authors": ["Jeremy"],
	"lflags" : ["+C:\\Users\\Jeremy\\Dropbox\\dsfml\\"],
	"dependencies": 
	{
		"dsfml:graphics": "~master",
	}
}
```

Step 4 - Compiling a basic D program
---

Now that we have our shared libraries and our DUB project set up, the rest should be a snap. Let's go ahead and write some code that uses DSFML to make a window and draw some stuff!

Open up the dub project's source directory, find app.d, and change it to the following:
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



Let's build this real quick, and check things out!

While in our dub project's main directory, open a terminal and type ```dub build```

This should get all DSFML dependencies downloaded and set up in your system, and assuming the path to the right shared/import libraries is correct, it'll compile and link the program for you. Make sure that your program can find the shared libraries when you run it, but that's it!



Look at him smile!

![Happy to see you!](http://i.imgur.com/hbt1IBH.png)

That should take care of the basics! Look out for more tutorials on all aspects of DSFML in the future!