This tutorial will outline the process of exporting a character from Blender 2.69 to CryEngine 3.4.5.  Be sure you are using CryEngine 3.4.5 because later versions of 3.5.X will generate Chunk Loader errors when attempting to load your characters into the engine.

A character consists of several key components: a soft body (or deformable) mesh attached to a skeleton.  For our basic character we will consider the export of a single mesh and skeleton.  Here is the character we will be exporting (generated using MakeHuman 1.0 alpha 7).

