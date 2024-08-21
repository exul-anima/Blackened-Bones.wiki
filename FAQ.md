### My animation and physics are playing too slowly!
Make sure the framerate of your scene in the Properties Editor under `Output Properties > Format` is **60 FPS**.

### Physics appear too heavy when shaking around the model!
~~Brawl likes it’s jiggle big-boned.~~ 

**This isn’t a bug.** If you import an animation along with the model the physics in blender should react as they do in-game (with the small exception of passive colliders, explained in the wiki). Brawl uses a lot of physical force to move its physics bones in-game since animations can flail around so wildly, so the bones are heavy to compensate for that.

### When I save and load up my blend file again, the physics exploded!
Just select your armature and swap between Object Mode and Pose Mode a few times. This is due to the underlying physics addon and isn't something in my control, but it'll right itself.

### The colliders in my project have disappeared, and I can't find them in Object Mode or Pose Mode!
**Don't worry, your colliders are still there!**

This is just a rare visual bug in the underlying physics addon, and is out of my scope to fix. Luckily there's an easy workaround. Export your character's WIP physics to HKX, start a fresh blend file and reimport your model, animation, and the physics you just exported out of your old project.

From there you can continue working on it as if nothing happened!