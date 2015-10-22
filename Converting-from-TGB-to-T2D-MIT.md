#Introduction#

Taking a TGB game and porting it to T2D isn't a trivial task. You should probably start by trying to build a simple game in the new engine just to get a feel for how everything works. Even if you're not planning on converting a game from the old engine, this guide will be helpful in learning the new features of the engine. We will try to keep this information updated, but it is more likely to become outdated than the rest of the wiki. If you find something that has changed please let us know and we will update this guide.

##Physics#

The first change is that the old physics engine has been removed and has been replaced with Box2d, an open source 2D physics engine. Inside the game engine this means that every SceneObject has a box2d body attached to it.  This body is processed every tick and actually contains the object's position, velocity, and size.  Box2d is also now used for collisions with new collision shapes. If you're game makes heavy use of physics or collisions you'll want to learn how they work, which you can do in the appropriate sections of the wiki.

##Mounting#

Mounting is gone. This was a feature that everyone used heavily. There are several alternatives. You could use a Joint to connect the two objects. For a completely ridgid connection you can create a composite sprite. Finally, for objects that don't move much you could write your own script-based mount function that moves both objects together. Mounting was hard on the engine and will probably not be returning.

##The Module System#

The engine now uses a great module system. It's possible to create one module and then basically ignore the system, but it's better to try to break your game into pieces and harness the system. This will allow you to make use of the asset system as well.

##Assets#

Assets are now loaded by modules automatically. This is done by creating taml files for every asset. This replaces the old method of creating datablocks. Again, the asset system can be used separately from the module system but it is much easier to use the system as it was intended.

##Particle Effects#
Particle effects now use a new file format, but the functionality has mostly stayed the same. There is a converter which can be found [here.](http://www.garagegames.com/community/blogs/view/23000)

#The List#

Besides the above features, the following things changed between TGB and T2D MIT. We've tried to make this complete but there might be more.

1. Only WAV audio files are currently supported. You'll have to convert ogg files to wav files.
1. The t2d prefix that was used on everything has been removed.
1. Static and animated sprites have been combined into a single sprite class.
1. There is no vector text object. The ImageFont object uses bitmap fonts.
1. World limits on SceneObjects have been removed.
1. The tile maps and layers have been replaced by CompositeSprite which use a different file format. A* is also gone.
1. The y-axis has flipped. Every y value will need to be inverted. That means that positive y values now represent up instead of down. This is true for velocity and positioning.
1. Superclass needs to be assigned before the actual class on an object. This is a bug and will be fixed.
1. Layer is now SceneLayer.
1. SceneGraph is now Scene.
1. The function setFrame() is now setImageFrame() and getFrame() is now getImageFrame().
1. Math functions now deal entirely with Degrees instead of Radians. 
1. Tangent functions now take the x value first instead of the y. 
1. The quadrants have also moved around because of the y-axis flip and a 90 degree rotation so that degrees match the unit circle.  (1,0) = 0 deg, (0,1) = 90 deg, (-1,0) = 180 deg, and (0,-1) = 270 deg
1. SetTimerOn() has changed to startTimer() and can now take a callback function name instead of automatically calling onTimer().  To stop the timer you now call stopTimer() instead of setTimerOff(). 
1. Timers, update call backs and schedules can only fire on simulation ticks. As a result, the times you give to these values are approximations. Smaller times will be less accurate.
1. The callback OnPositionTarget() has been replaced with OnMoveToComplete().

#Conculsion#

Converting a project to the latest version to Torque2D is a challenge. There are major design elements to consider like how to harness the module system and there are miniscule details to account for like changing function names. No matter how challenging, we encourage you to take the plunge. The pay offs of new features, latest enhancements, and new supported platforms are well worth the difficulty. Good luck!