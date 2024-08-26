# Tools Needed
Aside from blender and the required addons listed in the README, you'll need the following:
- BrawlCrate
- Dolphin Emulator

# Getting the Donor File
Once you install the addon, you will need to rip a particular file from the game to act as the donor for various data needed to make it work.

In your game ISO, use Dolphin to navigate to `\Fighter\ToonLink\FitToonLinkMotionEtc.pac` and rip this file. Then open the ripped file in BrawlCrate and Export (<u>**NOT**</u> Export Patched) the subfile `Havok Data [0]`. Save this file to the `\donorFile\` folder included with the addon as `donor.hkx`.

![image](https://github.com/user-attachments/assets/25af0b57-5266-426b-a5eb-442c9dba6dfa)

# Setting Up Your Model in Blender
In BrawlCrate rip your model in DAE format and import it using the BrawlBox model importer (**NOT** blender's default DAE importer!).

Optionally, playing an animation on your model in blender can help visualize how the physics will interact in-game, and is very highly recommended. Rip an animation of your choice in ANIM format and import it into blender on your model's armature.

Once you're done with this you can now import in the physics!