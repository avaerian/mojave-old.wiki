# Getting Started with Mojave
Welcome to the Mojave game engine! Mojave consists of many unique features that allow you to customize your game or application to the next level. Let's get started by setting up the game engine.

## Engine setup
The game engine will act as the core for all of the general features, such as the window, render and audio services. To create your engine, create a class that extends the `Engine` class from `org.avaeriandev.engine.Engine`. Your engine class should contain `onStart()` and `onTerminate()` methods, which allow for you to customize what occurs on startup and termination of the engine.

## Window creation
A window is a vital aspect to any application or game, allowing for the user to interact with the game visually. So, let's create one! Getting the window service is easy:
```java
WindowService window = super.getWindow();
if(window == null) throw new IllegalStateException("Window service is unavailable");
```

Now that the window service is accessible, let's configure our window to add some initial flags. An example can be seen here:

```java
window.setFlag(GLFW.GLFW_VISIBLE, false);
window.setFlag(GLFW.GLFW_RESIZABLE, true);
window.setFlag(GLFW.GLFW_FOCUSED, true);
```

The flags shown above allow for the window to be invisible initially for setup, allow the window to be resized after creation and add initial focus for input on creation. More documentation can be found for additional window flags/hints [here](https://www.glfw.org/docs/latest/group__window.html#gaeea7cbc03373a41fb51cfbf9f2a5d4c6).

Finally, once the window is configured to our liking, we can now create the physical window with the following line of code:
```java

// Width (int) in pixels of window
// Height (int) in pixels of window
// Title (String) of window
window.create(width, height, title);
```