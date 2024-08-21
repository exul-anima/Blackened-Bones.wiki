### My animation and physics are playing too slowly!
Make sure the framerate of your scene in the Properties Editor under `Output Properties > Format` is **60 FPS**.

### Physics appear too heavy when shaking around the model!
~~Brawl likes it’s jiggle big-boned.~~ This isn’t a bug. If you import an animation along with the model the physics in blender should react as they do in-game (with the small exception of passive colliders, explained in the wiki). Brawl uses a lot of physical force to move its physics bones in-game since animations can flail around so wildly, so the bones are heavy to compensate for that.