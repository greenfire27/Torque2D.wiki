Taking a TGB game and porting it to T2D isn't a trivial task - writing a guide for that would be equally challenging. In some ways, just making a simple prototype in T2D MIT will give you a good feeling for the amount of work one would need to do to port a finished or near-finished game to it.

Some stuff off the top of my head:

1. First you would have to decide how to package your game within the module system.

2. All assets would need to be converted to use new asset system
Changing datablocks to TAML
Keep in mind not all static fields are the same
Particle effects would have to be completely remade from scratch
Only WAV audio files are currently supported
3. Every single SceneObject class is different now
no more t2d prefix
static and animated sprites combined into Sprite class
no vector text object, it's bitmap based in MIT
major changes in the physics system - affects collision shapes, mounting, world limits, link points, etc
no tile maps or tile layers - have to use the CompositeSprite system instead, A* is also gone
4. TorqueScript will look and feel familiar, but you will have to learn what methods apply to each object
behaviors work more or less as before, with the addition of behavior connections plus ScriptObjects and Scenes can now have behaviors attached to them
5. GUI objects are pretty much the same, all the new examples use TAML to build GUIs though

I'm sure there's plenty I've forgotten about in this short summary. The more you use T2D MIT, the easier it will be to assess how much effort it will be to port from TGB.