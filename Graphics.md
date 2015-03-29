The Graphics module is probably the biggest one in the framework. It brings on the table a lot of rendering helpers and methods for drawing with canvas, and there will be a lot more new things here with time. Graphics gives you the possibility to draw your objects in two ways:

* direct drawing: calling the Graphics module directly to draw something. For example: `Graphics.drawRect(...)`.
* object wrapping: calling an object's draw method that will wrap inside several Graphics.XXX calls. Or you can even access directly the canvas and the context from the Graphics module (Graphics.canvas and Graphics.context respectively).

By default, the Graphics module allows you to draw primitives (rectangles, circles, arcs, polygons, regular polygons, lines) as well as text, images (cropped and non-cropped, with basic transform capabilities - position, size, scale and rotation) and using "blur". You can define whether the Graphics module will clean up the buffer or you will do it (to create more interesting blur effects) and you can even "pixelify" the output to make pixelart/8-bit games.

**IMPORTANT**: there are several considerations you should know:

* Color (**r, g, b, a** components for **Red**, **Green**, **Blue** and **Alpha**) are always normalized values between 0..1.
* Position: all the values you pass as position coordinates (**x, y**) are from the **upper left corner** of the image or primitive.
* Rotation and scale: the values passed for rotation and scaling are considered from the **center** of the image or primitive.

### Camera

The Camera is a simple class/singleton that allows you to control what you see and where you see it. All types of effects are possible thanks to it (scrolling, parallax, fade-in/out, shake fx, UI, etc). Feel free to check it and extend to create your custom camera!

### Sprite

The basic image rendering class. It allows you to display images (cropped or not) with basic transform capabilities + opacity, and it also includes basic collision functionality.

### Atlas

A simple way to get sprites packed into bigger images. Quite handy.

### Label

Wrap your text into a label object, with all the properties you might expect from it (position, size, color, alpha, font, etc).

### Button

A basic implementation to check how to make buttons. 

### Particles

Just the skeleton implementation of particle systems + particles, with and without images. Heavily based in Pools and also a good sample for them. Totally WIP, be careful!
