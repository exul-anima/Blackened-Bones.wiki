# Importing into Blender
Once you have your model and/or animation imported into blender, enter Object Mode, select the visible armature, and go to the importer in the blender via `File > Import > Brawl HKX`. Select the file you want to import from the dialog box and it should import just fine.

Once import is complete, you'll see the armature in Pose Mode, with lots of capsule shapes attached to the bones. These capsules are the **physics colliders**, which are the invisible shapes that actually do the colliding for physics calculations. They're meant to be approximate shapes of the things in the visual model you want to collide, so don't worry about matching exact shapes. Consider it a rough "ragdoll" approximation.

<image src="https://github.com/user-attachments/assets/fef8dd49-6202-4af7-b7d6-475cccbf2f01" width="500">

_The colliders of Toon Link's physics setup, with bones hidden to see them better._

# Preview and Playback
By default, to edit the colliders you need to be in Pose Mode. To preview how they move, switch to Object Mode. By default, you can only see the collider shapes in Pose Mode while editing. These settings can be changed later, but for now this will do.

To play the physics sim, click the play button at the bottom of the viewport (or press Shift + Space). If the sim playback is choppy, pre-calculate the sim by placing the timeline's playhead at the end and going to the Properties Editor (in `Scene Properties > Rigid Body World > Cache`), selecting Calculate to Frame.

<image src="https://github.com/user-attachments/assets/7e3632f0-c4df-46fa-8d97-8d445a203f64" height="500">

_Rigid Body World Cache settings._

If the physics suddenly stop or cut off midway through animation, change the simulation start and end values (also pictured above) to the beginning and end frames of your animation.