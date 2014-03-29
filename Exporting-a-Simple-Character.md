This tutorial will outline the process of exporting a character from Blender 2.69 to CryEngine 3.4.5.  Be sure you are using CryEngine 3.4.5 because later versions of 3.5.X will generate Chunk Loader errors when attempting to load your characters into the engine.

A character consists of several key components: a soft body (or deformable) mesh attached to a skeleton.  For our basic character we will consider the export of a single mesh and skeleton.  Here is the character we will be exporting (generated using MakeHuman 1.0 alpha 7).

XXX

A couple of things to keep in mind when creating your character:

1.) Keep your character as low poly as possible.  Recommended: vertexCount < 10,000  
2.) Use as minimal bones as possible.  Recommended: boneCount < 100  
3.) ALWAYS name your character object and corresponding mesh and ALWAYS name your skeleton object and corresponding armature (it doesn't matter what you call them, but NEVER use spaces in names; use underscores instead)!
4.) Do not parent your character to your skeleton yet - the tutorial will address when to do this!!!

For your character to export successfully and look as expected in the CryEngine you have to follow these steps very carefully!!!

Step 1:  Create Your Character's Mesh.

Begin by modeling your character, however you choose.  Avoid bad geometry such as degenerate faces and non-manifold geometry.  If you run into problems with these bad geometries later on while exporting, see the following articles on how to identify and fix them...

XXX

...Avoid triangles at all costs when modeling your character.  This is very important because triangles do not respond well to deformation and your character will not animate well.


