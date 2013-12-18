###This page may still be in the process of getting updates. Please [email](mailto:dehaan.jeremiah@gmail.com) me if you have issues.

Now that we have our shared libraries built, it's time for us to get something that actually runs. To simplify the building process, I go over how to get static libraries that contain the D wrapper code and then build a basic DSFML program. Before we get started, make sure you have actually downloaded the [DSFML sources](https://github.com/Jebbs/DSFML).


Step 1 - Building D Static Libraries
---
The D static libraries are what will contain the actual code that makes SFML usable with D when we build our programs. These are actually extremely easy to build as a build script is included with the sources named "build.d". Unfortunately, it currently only supports DMD. To run the build script, simply open up a shell, navigate to the DSFML directory, run "rdmd build.d", and it will auto build your D static libraries. In the future there will be more options when running the included build script. The naming convention used for the static libraries is dsfml-xxx-2.a.

Step 2 - Getting some code
---
Before we build anything, we'll need some code *to* build! Let's go ahead and write some code that uses DSFML to make a window and draw some stuff! I put the following code into a file named ```main.d```.

Let's look at the code:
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


Step 3 - Compile!
---
Let get our command line set up so that we can see it in action! Sadly, the CMake system does not correctly link everything correctly into our shared libraries, so we'll need to link to a few more things than just the DSFML libraries.

*Notes:* In the command line below, "DSFML/scr" will be the directory where the D source files are located, "DSFML/lib" is the directory where the D static libraries are located, and "DSFMLC/lib" is the directory where the  C/C++ shared libraries are located.

```
dmd main.d -IDSFML/scr -L-LDSFMLC/lib -L-LDSFML/lib -L-ldsfml-graphics-2 -L-ldsfml-window-2 -L-ldsfml-system-2 -L-ldsfml-graphics -L-ldsfml-window -L-ldsfml-system -L-ljpeg -L-lGL -L-lGLU -L-lfreetype -L-lGLEW -L-lX11 -L-lXrandr
```
A few more libraries are/might be required for the audio and network modules. Stay tuned for a concise list!

Using this command line, and assuming all of your directories are right, your code should have no problems compiling. Make sure that your program can find the shared libraries when you run it.



Look at him smile!

![Happy to see you!](http://i.imgur.com/hbt1IBH.png)

That should take care of the basics! Look out for more tutorials on all aspects of DSFML in the future!