**Introduction:**

This tutorial will cover the creation and export of a simple FPS weapon with accompanying FP arms.  This is a project that can be broken into several key components addressed in the lines to follow.

Contents:

01 - Directory setup.  
02 - Modeling the FPS Weapon.  
03 - Setting up the Weapon Bones.  
04 - Modeling the FP arms.  
05 - Rigging and Skinning the FP arms.  
07 - Assigning Materials.  
08 - Unwrapping and Texturing Your Meshes.  
09 - Preparing for Export.  
10 - Exporting Your FPS with CryBlend.  
11 - Adjusting File References.  
12 - Implementing Your FPS in CryEngine

***

**What You Will Need:**

1.) Please follow the below link to download the latest version of CryBlend if you don't have it already.  For this tutorial we will be using version 4.12.1.

[Get CryBlend v4.12.1](https://github.com/travnick/CryBlend/archive/4.12.1.zip)

2.) Next you will need Blender 2.65.  You should be able to use any version 2.65 through 2.68 but I will be using Blender 2.65 for this tutorial.  You can download Blender 2.65 below.

[Get Blender 2.65](http://download.blender.org/release/Blender2.65/)

3.) For this particular tutorial we will be using MakeHuman.  MakeHuman is a program that specializes in creating realistic and anatomically correct human models.  We will be using it to generate the mesh and armature for our character.  Download MakeHuman 1.0 alpha 7 below.

[Get MakeHuman 1.0 alpha 7](http://www.makehuman.org/content/download_alpha_7.html)

4.) This tutorial will be using CryEngine 3.4.5.  Please use this version of CryEngine for the best results.  CryEngine 3.5 should **not** be used as it contains several bugs which will cause errors with character export.

[Get CryEngine 3.4.5](http://www.crydev.net/dm_eds/files/General_Downloads/CryENGINE_PC_v3_4_5_6666_freesdk.zip)