Taking a TGB game and porting it to T2D isn't a trivial task - writing a guide for that would be equally challenging. In some ways, just making a simple prototype in T2D MIT will give you a good feeling for the amount of work one would need to do to port a finished or near-finished game to it.

Some stuff off the top of my head:

1. First you would have to decide how to package your game within the module system.

2. All assets would need to be converted to use new asset system
Changing datablocks to TAML
3. Keep in mind not all static fields are the same
4. Particle effects would have to be completely remade from scratch
5. Only WAV audio files are currently supported
6. Every single SceneObject class is different now
7. no more t2d prefix
8. static and animated sprites combined into Sprite class
9. no vector text object, it's bitmap based in MIT
10. major changes in the physics system - affects collision shapes, mounting, world limits, link points, etc
11 no tile maps or tile layers - have to use the CompositeSprite system instead, A* is also gone
12. TorqueScript will look and feel familiar, but you will have to learn what methods apply to each object
behaviors work more or less as before, with the addition of behavior connections plus ScriptObjects and Scenes can now have behaviors attached to them
13. GUI objects are pretty much the same, all the new examples use TAML to build GUIs though
14. The y-axis has flipped. Every y value will need to be inverted.
15. Mounting is gone. Instead use joints or composite sprites.
16. Superclass now for some strange reason needs to be assigned before the actual class
17. Layer is now SceneLayer
18. Scenegraph is now Scene
19. getPositionX() and getPositionY() are missing, but the matching setter functions are still available.  I created script functions to replace them then later added them back into the engine.
20. setFrame() is now setImageFrame() and getFrame() is now getImageFrame()
1. Math functions now deal entirely with Degrees instead of Radians. Tangent functions now take the x value first instead of the y. The quadrants have also moved around because of the y-axis flip.  (1,0) = 0 deg, (0,1) = 90 deg, (-1,0) = 180 deg, and (0,-1) = 270 deg
1. SetTimerOn() has changed to startTimer() and can now take a callback function name instead of automatically calling onTimer().  To stop the timer you now call stopTimer() instead of setTimerOff(). Schedules also are not accurate at numbers smaller than 32 since they have to wait for the simulation to tick.
1. The callback OnPositionTarget() has been replaced with OnMoveToComplete()