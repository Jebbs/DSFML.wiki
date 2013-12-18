Now that we have shared libraries, let's get some code going using DUB. DUB is a fantastic tool that will assist you in managing your code, its dependencies, and building your projects. If you haven't downloaded it yet, you can do so [here](http://code.dlang.org/download). For more general information on DUB, look [here](http://code.dlang.org/about).


Step 1 - Setting up your DUB application
---
Just like with any new DUB built application, we'll get it initialized. Go to the directory of your choosing, open a terminal, and type(for this exercise) ```dub init dsfml-dubtest```. This will create a new directory with our new dub project set up for us.


Next we'll need to set up the package.json to link with the DSFML-C shared libraries. For that, all we'll need to do is add the dsfml graphics package in the dependency list and let the linker know where the shared libraries(Linux/OSX) or import libraries(Windows) are located.

My json file on Windows looks like this:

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

OSX, the only difference should be the ```lflags``` line, which will look more like this:
```
"lflags" : ["-L/path/to/libraries/"],
```

On Linux, however, we'll need to add a little bit more:
```
"lflags" : ["-L/path/to/libraries/ -ljpeg -lGL -lGLU -lfreetype -lGLEW -lX11 -lXrandr"],
```

A few more libraries are/might be required for the audio and network modules. Stay tuned for a concise list!


Step 2 - Getting some code
---

Now that we have the DUB project set up, we need some code for it to run.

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

Step 3 - Compile!
---
While in our dub project's main directory, open a terminal and type ```dub build```

This should get all DSFML D code downloaded and set up in your system, and assuming the path to the right shared/import libraries is correct, it'll compile and link the program for you. Make sure that your program can find the shared libraries when you run it!



Look at him smile!

![Happy to see you!](http://i.imgur.com/hbt1IBH.png)

That should take care of the basics! Look out for more tutorials on all aspects of DSFML in the future!