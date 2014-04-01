**Introduction:**

This tutorial will cover the creation and export of a simple human character with 2 basic animations.  Character export is a very particular process in CryBlend and if you are not careful you will most likely encounter an error.  With characters it is best to move a little bit slower and double check that everything is correct before moving on.

***

**What You Will Need:**

1.) Please follow the below link to download the latest version of CryBlend if you don't have it already.  For this tutorial we will be using version 4.12.1.

[Get CryBlend v4.12.2.X.dev](https://www.dropbox.com/sh/w0srocs0kd2v0y7/rzb7_FVLyG)

2.) Next you will need Blender 2.65.  You should be able to use any version 2.65 through 2.68 but I will be using Blender 2.65 for this tutorial.  You can download Blender 2.65 below.

[Get Blender 2.65](http://download.blender.org/release/Blender2.65/)

3.) For this particular tutorial we will be using MakeHuman.  MakeHuman is a program that specializes in creating realistic and anatomically correct human models.  We will be using it to generate the mesh and armature for our character.  Download MakeHuman 1.0 alpha 7 below.

[Get MakeHuman 1.0 alpha 7](http://www.makehuman.org/content/download_alpha_7.html)

4.) This tutorial will be using CryEngine 3.4.5.  Please use this version of CryEngine for the best results.  CryEngine 3.5 should **not** be used as it contains several bugs which will cause errors with character export.

[Get CryEngine 3.4.5](http://www.crydev.net/dm_eds/files/General_Downloads/CryENGINE_PC_v3_4_5_6666_freesdk.zip)

**Important!**

Navigate to your CryEngine 3.4.5 folder and locate the 'Game' directory.  Enter this directory and create a new directory called 'Objects'.  **'Objects' is case sensitive** so make sure it is capitalized!  Under this new directory, create a new directory called 'Blender'.  This is where we will export all of our Blender assets to.

***

**An Overview of the Process:**

![pic](https://f.cloud.github.com/assets/6201009/1918191/21824d36-7db7-11e3-8c7a-1606aedbaac7.jpg)

***

**Step 1 - Creating Your Character:**

Let's jump right in.  The first thing we need to do is create a character.  Begin by opening MakeHuman.  For convenience, place MakeHuman, Blender, and CryEngine as shortcuts on your desktop.

When MakeHuman loads up, you should see a base character displayed and a tool bar to the far left entitled 'Main'.  At the top of the tool bar you should see a slider which reads 'Gender'.  Slide this bar to the far left to get a totally female character or to the far right to get a totally male character.  We won't worry about details for now.

![pic](https://f.cloud.github.com/assets/6201009/1927640/fa37a87e-7e61-11e3-84a1-1d88cb4ab873.jpg)

Next, we need to export our character to Blender.  If you look to the top of the window, you will see a number of tabs (tabs are referred to in the following manner:  'menu --> submenu').  At the moment, you are most likely under 'Modeling --> Macro'.  To export your character, navigate to the tab 'Files --> Export'.  On the left you should see a tool bar appear entitled 'Format'.  Make sure you select 'Blender Exchange (mhx)'.

In the 'Options' pane on the right, select the following features (as seen in the below screenshot).  
_Features:  'Version 2.5', 'Feet on ground', 'Use simple rig'._

To export your character, type a name in the box available such as 'character' and press 'Export' to export the .mhx file.

![pic](https://f.cloud.github.com/assets/6201009/1927666/1eb0e03e-7e63-11e3-8171-8ccd0f2c624f.jpg)

The next step is to navigate to the directory of your exported character.  Your export should be located under 'makehuman --> exports'. Your 'makehuman' directory should be located wherever you chose to place it when you first installed the program.  If you do not know where your 'makehuman' folder is, you may search for it.  On Windows, you can do this by going to the 'Start Menu' and typing 'makehuman' into the search bar.  Your exports should be located under a folder called 'exports' which is located in the 'makehuman' directory.

After you have found the 'export' folder, I recommend making a desktop shortcut to this folder for ease of access.  This step is not necessary, but useful if you need to delete/check files.  To make a desktop shortcut, right click on the 'export' folder and select 'Create shortcut'.  Click and drag the created shortcut to the desktop.

![pic](https://f.cloud.github.com/assets/6201009/1927929/322af7a2-7e6e-11e3-8808-12557bb4f98c.jpg)

***

**Step 2 - Importing Your Character Into Blender:**

Congratulations!  You have now created your character and are ready to move on to importing your character into Blender.  Start by opening Blender (here I will be using Blender 2.65).

Before we can import our character into Blender, we will need to enable the MakeHuman Importer.  To do this, at the top of the Blender window select 'File --> User Preferences'.  The User Preferences window should open up.

![pic](https://f.cloud.github.com/assets/6201009/1927824/4557b15c-7e6a-11e3-8566-44c83a8006f2.jpg)

With the User Preferences window open, navigate to the 'Addons' tab.  In the search bar, type 'makehuman' and you should see the MakeHuman Importer appear on the right.  Check off the check box to the right of the MakeHuman Importer to enable it.  To save these settings so that the MakeHuman Importer will always be enabled when Blender is opened, press the button 'Save as Default' at the bottom of the window.  You may now close out of User Preferences.

![pic](https://f.cloud.github.com/assets/6201009/1928098/0313ddb0-7e75-11e3-8a0e-76a884521402.jpg)

Now we are ready to import the MakeHuman character.  At the top of the Blender Window, select 'File --> Import --> MakeHuman (.mhx)...' and navigate to the location of your character that we found earlier, under 'makehuman --> export'.  Once you have selected your file press the <ENTER> key or the 'Import' button to continue.  Your character should appear in the Blender scene after a short time.

![pic](https://f.cloud.github.com/assets/6201009/1928041/24a25c5c-7e72-11e3-92ed-be0519b50c1f.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928043/2a70371c-7e72-11e3-87c0-03dc142cc5ee.jpg)

With your character file now loaded into Blender, you will want to save your scene.  At the top of the Blender window, navigate to 'File --> Save' and name your .blend file 'character'.  Navigate to the directory 'CryEngine3.4.5 --> Game --> Objects --> Blender', which we created at the start of the tutorial.  If you haven't already made the directories 'Objects --> Blender', do so now.  **'Objects' is case sensitive** so make sure it is capitalized!  As seen in the image below, create a new directory under the 'Blender' folder and call it 'character'.  This is where we will be placing all our files for this character.  Name your .blend file 'character' and press the <ENTER> key or the 'Save' button to save.

![pic](https://f.cloud.github.com/assets/6201009/1928205/7f30327e-7e78-11e3-95d2-01e477f70deb.jpg)

***

**Step 3 - Preparing your Character for Export with CryBlend:**

**I. Mesh Cleanup:**

![pic](https://f.cloud.github.com/assets/6201009/1928471/78153abc-7e81-11e3-8942-8537d346936f.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928474/80c8bfd0-7e81-11e3-87fb-481aaad13c70.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928475/86f68f40-7e81-11e3-8f09-03993e277193.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928476/8d49bae8-7e81-11e3-9c64-3625826870c3.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928477/9530dc0a-7e81-11e3-99cd-aa6e86d58103.jpg)

***

**II. Setting up Materials and Textures:**

![pic](https://f.cloud.github.com/assets/6201009/1928787/41e0ccbe-7e8a-11e3-98c8-6a48842cfa05.jpg)

Changes:

character__1__skin__physDefault  
character__2__mouth__physDefault  
character__3__eyes__physDefault  
character__4__brows__physDefault  
character__5__inviso__physDefault  
character__6__red__physDefault  
character__7__green__physDefault  
character__8__blue__physDefault

![pic](https://f.cloud.github.com/assets/6201009/1928790/48c65fda-7e8a-11e3-99e5-e74ee1e7aa3e.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928791/4e14e56a-7e8a-11e3-983e-7ad5ce1d12e0.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928792/52b586c4-7e8a-11e3-9240-db19eff57eec.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928794/60141b00-7e8a-11e3-9ea2-182494d9f23b.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928798/67f206d4-7e8a-11e3-856b-e0888f1747bb.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928801/6e73b41c-7e8a-11e3-8c3c-d0196ed01b1c.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928803/78bbf3b2-7e8a-11e3-8989-dcf681ec26e4.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928805/7e6b85d4-7e8a-11e3-897e-f96e8fc9936c.jpg)

![pic](https://f.cloud.github.com/assets/6201009/1928806/84118e16-7e8a-11e3-88af-5ce61d4c9e42.jpg)

***

**III. Weight Correction:**

![pic](https://f.cloud.github.com/assets/6201009/1936528/2dc33306-7f0d-11e3-8a97-745c0a18ef30.jpg)

***

**Step 4 - Exporting Your Character With CryBlend:**

