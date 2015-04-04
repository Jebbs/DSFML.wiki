So close!
===

The next release of DSFML is almost ready, and all the work is being done on the [2.1-rc branch](https://github.com/Jebbs/DSFML/tree/2.1-rc). This page is an attempt to get things going for people that would like to test out the work in progress branch while I put together real tutorials.

Step 1:
===

The first step is getting a copy of the C/C++ backend DSFML needs to run properly. The new backend is called DSFMLC, and it includes all of SFML plus the C glue code to connect it to D. I don't have any prebuilt binaries yet, but building from source is easy as long as you have CMake and a C/C++ compiler installed. On Linux, you'll also need to install a few [dependedcies](http://www.sfml-dev.org/tutorials/2.0/compile-with-cmake.php#installing-dependencies). For Debian based distros, this is what I use:
```
sudo apt-get install -y libpthread-stubs0-dev libgl1-mesa-dev libx11-dev libxrandr-dev libfreetype6-dev libglew1.5-dev
```

Assuming git is also installed, the following will build the backend:
```
git clone https://github.com/Jebbs/DSFMLC
cd DSFMLC
cmake .
make
```
If you are building 64 bit libraries on Windows, you'll want to use `nmake` instead of `make` if you are using VS C++. If you are building 32 bit libraries and you plan on using dmd, you'll need to run implib(you can find it [here](http://ftp.digitalmars.com/bup.zip)) on the produced .dll libraries in order to get import libraries dmd likes.

If you are still in the DSFMLC directory and with implib in PATH this should work:

```
implib /s lib\dsfmlc-system.lib lib\dsfmlc-system.dll
implib /s lib\dsfmlc-network.lib lib\dsfmlc-network.dll
implib /s lib\dsfmlc-audio.lib lib\dsfmlc-audio.dll
implib /s lib\dsfmlc-window.lib lib\dsfmlc-window.dll
implib /s lib\dsfmlc-graphics.lib lib\dsfmlc-graphics.dll
```

Step 2:
===

The second step is compiling a test program. The easiest way to do this is via dub.

In your dub.json, make sure you give the linker the location of the DSFMLC libraries. You'll also want to mark your dependencies section like this:

``` json
    "dependencies": 
    {
        "dsfml:graphics": "~master"
    }
```


Using this bit of code for your app.d
``` d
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

Building and running this should give you a goofy smiling face. 


If you want to build via the command line, I have made a script that will build d static libraries to ease the process. The following will download everything and build it for you.

```
git clone https://github.com/Jebbs/DSFML
cd DSFML
dmd build.d
./build
```
If you run the build executable with -help, it will show you some of the other things it supports.

If you build using ldc or gdc it will be detected and the libraries produced will be for that compiler. This is untested on Windows and OSX, but it works for certain on Linux. 

With static libraries in hand, let's build.

On Windows, it should look something like this:
```
dmd main.d  -IDSFML\src\ -L+DSFMLC\lib\ -L+DSFML\lib\ dsfml-graphics.lib dsfml-window.lib dsfml-system.lib dsfmlc-graphics.lib dsfmlc-window.lib dsfmlc-system.lib
```
or
```
dmd main.d -m64 -IDSFML\src\ -L/LIBPATH:DSFMLC\lib\ -L/LIBPATH:DSFML\lib\ dsfml-graphics.lib dsfml-window.lib dsfml-system.lib dsfmlc-graphics.lib dsfmlc-window.lib dsfmlc-system.lib
```

On Linux and OSX:
```
dmd main.d -IDSFML/scr -L-LDSFMLC/lib -L-LDSFML/lib -L-ldsfml-graphics -L-ldsfml-window -L-ldsfml-system -L-ldsfmlc-graphics -L-ldsfmlc-window -L-ldsfmlc-system
```

Where DSFML/scr is the location of DSFML's source, DSFML/lib is the location of the DSFML static libraries, and DSFMLC/lib is the location of the DSFMLC shared libaries.

Hopefully this is enough to get things going. If you have issues building, please [email](mailto:dehaan.jeremiah@gmail.com) me. 