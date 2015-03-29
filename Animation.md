The Animation module is the newest of the lot so far, and it introduces a lot of concepts from Unity.

Basically, a single animator can control several animations, hence each entity might have one animator. Animators control several clips (AnimClip), which are collections of keyframes. These keyframes can be any numerical data or callbacks functions with **any** number of parameters. 

The best part of this is that the animation data on the clips can be reused to other objects, and that all clips can have references to ANY objects you desire. You must just pass the right actor to the animator and it will do everything for you. For this reason, actors are defined by any string id you want to assign in the clips.

### AnimKey

An AnimKey is basically a data value for a keyframe. It can store any kind of value for any kind of property. You can pass in an easing function to define how the property will be tweened (if easing is enabled for the animation). 

### AnimKeyCall

If AnimKey is a basic data value for a keyframe duration, an AnimKeyCall is a holder for a function callback. This type of keyframe value basically calls a function of any object you put as an actor and passes the parameters. This is very powerful and allows you to do real animation based logic: for example, the type of thing you could see on a game like Infinity Blade. In fact this is so powerful, that you can do an spritesheet animation based with this just calling setUV and changing the proper values. Magic.

### AnimClip

An AnimClip is a single animation: a collection of keyframes. This keyframes are just duration values wrapping something that happens to objects: can be done using easing or not. Can be a valur of a property, or a callback to function. A single animation clip can contain the data for a single animation, ie. "walking", "dying", etc.

Note that the actor defined here is always an string (an id, a name) to make the animclips *reusable* by other entities. This way, the animator can define a new object for the actor and still use the data of another actor/entity/object.

In short: one clip is a single animation. It can animate any object or actor passed and can have any number of keyframes. Keyframes can be mixed and disordered in its definition (you can mix them up and they will be played still properly following the time they should trigger at). Frames can define custom easing functions and you can add AnimKey's or AnimKeyCall's.

### Animator

The animator is the class responsible for the actual animation: you need this one to  play/pause/stop clips. You can have as many animators as you want, but shouldn't have more than one per entity. When adding AnimClips to the animator, the animator itself sets as the father of the clips. If you try to animate the clips without an animator, it will fail because it is the animator the one that has the link actor > object.

IMPORTANT: you need to manually update it, or just do this.add(this_animator) to your  entity/state/whatever.
