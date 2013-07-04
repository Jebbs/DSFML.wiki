Here is a short example, to show you how simple it is to use DSFML:
```
module example;
import dsfml.system;
import dsfml.window;
import dsfml.graphics;
import dsfml.audio;
import std.stdio;

void main()
{
    // Create the main window
    auto window = new RenderWindow(VideoMode(800, 600), "DSFML window");

    // Load a sprite to display
    Texture texture = new Texture();
    if(!texture.loadFromFile("cute_image.jpg"))
    {
        stderr.writeln("Failed opening texture");
        return;
    }
    auto sprite = new Sprite(texture);

    // Create a graphical text to display
    Font font = new Font();
    if(!font.loadFromFile("arial.ttf"))
    {
        stderr.writeln("Failed opening font");
        return;
    }
    auto text = new Text("Hello DSFML", font, 50);

    // Load a music to play
    Music music = new Music();
    if(!music.loadFromFile("nice_music.ogg"))
    {
        stderr.writeln("Failed opening music");
        return;
    }

    // Play the music
    music.play();

    // Start the game loop
    while(window.isOpen())
    {
        // Process events
        Event event;
        while(window.pollEvent(event))
        {
            // Close window
            if(event.type == Event.Closed)
                window.close();
        }

        // Clear screen
        window.clear(Color.Black);

        // Draw the sprite
        window.draw(sprite);

        // Draw the string
        window.draw(text);

        // Update the window
        window.display();
    }
}
```