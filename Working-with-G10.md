# Working with G10
This section is dedicated to working with the G10 client.

# Initialization
You must first define a main function, and include the G10 header file.
```c
#include <stdio.h>

#include <G10/G10.h>

int main(int argc, const char *argv[])
{
    return 0;
}
```

Now is a great time to make sure your program compiles and executes. 

Next, you must create an instance configuration file. You can configure your own file in your browser [right now](https://github.dev/Jacob-C-Smith/G10-Schema/blob/main/examples/instance/bare%20instance.json) . **Try using autofill**. When you are finished, save the file to your computer. There is also an [instance schema](https://github.com/Jacob-C-Smith/G10-Schema/blob/main/instance-schema.json), if you prefer. Make sure you have at least a ```"name"``` property. Once you have an instance config, you can load it by calling ```g_init```

```c

// Initialized data
GXInstance_t  *instance  = 0;

// Create an instance
g_init(&instance, "path/to/instance.json");
	
...

// Stop using G10
g_exit(instance);

return 0;
```

# Creating a scene
*For information on creating a scene, please see [gxport](https://github.com/Jacob-C-Smith/gxport).*, or retrieve a demo scene from TODO

# Loading a scene
Now that you have initialized G10, you can load a scene. 
```c

// Initialized data
GXInstance_t  *instance  = 0;
GXScene_t     *scene     = 0;

// Create an instance
g_init(&instance, "path/to/instance.json");

// Load a scene
load_scene(&scene, "/path/to/scene.json");
...
```
Calling ```load_scene``` only loads the scene into memory. To use it, you have to set the active scene in the instance.
```c
// Load a scene
load_scene(&scene, "/path/to/scene.json");

// Set the active scene
instance->active_scene = scene;
```


# Game loop, rendering a scene
Now that you have an active scene, you can start processing input, rendering, simulating physics, etc. The most straightforward way to do this is the game loop, which you are likely familiar with. The game loop will be used for this article, but G10 provides a more scalable solution called the scheduler.
```c
...

instance->running = true;

while(instance->running)
{
    process_input(instance);
    render_frame(instance);
}

...
```
This should start drawing your scene.

# Inputs
For anything to happen, you have to get user input. This requires an input configuration file. 