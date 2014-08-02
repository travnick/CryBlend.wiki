### Warning:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787201/c6aa884a-1a07-11e4-8496-dd66a2025923.png)
### Translation:
Each bone in a skeleton points to one vertex group.  The vertex groups hold weight data for all the vertices in the mesh and tell Blender how much influence each bone has over its effected vertices.  Vertices can belong to several vertex groups at a time.  CryEngine does not like it when vertices belong to more than 4 vertex groups, thus generating this warning.
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787282/6da196ac-1a0d-11e4-98a2-94397d23c2ef.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/3787285/6da67b0e-1a0d-11e4-9efb-881a17145914.png)

### Warning:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787202/c6ac9978-1a07-11e4-8e46-7fd4fcb74816.png)
### Translation:
A single vertex can be influenced by multiple bones at the same time.  Therefore a vertex may have several partial weights, where the weight is between 0 and 1 and determines what fraction of influence the bone has over it.  It only makes sense that the sum of the partial weights must equal 1 (or 100%).  Blender, however, does not restrict this, allowing for the possibility of 1.5 as a total weight.

This leads to underweight and overweight vertices.  Underweight vertices have a total weight less than 1 and overweight vertices have a total weight greater than 1.  CryEngine does not like underweight and overweight vertices, thus generating this warning.
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787286/6da6defa-1a0d-11e4-9fa6-c21c7a37c6aa.png)

### Warning:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787209/c6c35b0e-1a07-11e4-8669-afbe0a9884ff.png)
### Translation:
Your character has weightless vertices.  Weightless vertices are vertices that have weights of 0, usually created when automatic weighting fails produce the desired effect for all vertices or when overlooked during manual weight painting.  They are a bit tricky to detect but here is solution that is very easy and comprehensive...
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787377/c27d0a98-1a13-11e4-82c9-2303bdc7c091.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/3787379/c27fbffe-1a13-11e4-877f-eddbdcd0615b.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/3787378/c27f8a20-1a13-11e4-91ea-a9ce0ba802e2.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/3787380/c280b148-1a13-11e4-9425-a0abbe3fdba6.png)

### Warning:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787210/c6c36c2a-1a07-11e4-99c9-eb977f3a8ed9.png)
### Translation:
You haven't yet added fakebones to your skeleton.  Do this and you should be all set.
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787350/f5ba12a4-1a11-11e4-88f1-a938a3484e36.png)

### Warning:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787203/c6ad0bba-1a07-11e4-8456-17a084b8f47a.png)
### Translation:
CryEngine requires that you name all of your materials using the following convention:
**libraryName__ID__materialName__physicsType**

**libraryName** - the name of your CryExportNode and the object to be exported.  
**materialName** - the name of your material.  
**ID** - the number of the material (do not skip any numbers and always start on 1).  
**physicsType** - the type of physics you want your object to have.  Choose between:
* **physDefault** – Normal physical collision, the object cannot be walked through, shot through, etc.
* **physNone** – No collision, object is visible, but the player can walk straight through.
* **physProxyNoDraw** – Normal physical collision but the object will not actually be displayed in the engine, this is used for simpler versions of meshes specifically used for physical collision called physics proxies.
* **physNoCollide** – This is used to mark the areas of an object (usually vegetation) where touch bending can occur.
* **physObstruct** – Stops the AI seeing through the object but allows it to be walked through, used for plants such as grass.

### Important:
Always use **DOUBLE** underscores between items.

**USE** __ **NOT** _

### Examples:
car__1__hull__physDefault  
car__2__wheels__physDefault  
car__3__windows__physDefault

house__1__walls__physDefault  
house__2__proxy__physProxyNoDraw  
house__3__doors__physDefault  
house__4__windows__physDefault

### Warning:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787204/c6ae0b0a-1a07-11e4-8b0b-33c42d7b9873.png)
### Translation:
Your object is missing a material.  Add one and you should be ready to go.

### Error:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787205/c6af0f6e-1a07-11e4-93ae-cc58aed47f0b.png)
### Translation:
Degenerate faces are faces in which 3 or more vertices of a face lie along the same line. Degenerate faces have zero area because the area cannot be calculated for the face.  CryEngine does not like degenerate faces and will generate this error if any are present.
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787283/6da1f944-1a0d-11e4-85be-dc2bb627d33c.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/3787284/6da3186a-1a0d-11e4-8d94-891fdd6ee8a0.png)

### Error:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787207/c6bfcb42-1a07-11e4-974a-5c214a10ec28.png)
### Translation:
You haven't yet added your object to a CryExportNode!  A CryExportNode is a way of grouping several objects under one asset.  For instance, a house might consist of many objects - a door, several windows, etc. - but all these objects grouped under one CryExportNode will export as one asset.
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787305/83979960-1a0e-11e4-8977-79fd46cc347e.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/3787306/8397ba44-1a0e-11e4-9013-90f5166422db.png)

### Error:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787206/c6bf2e94-1a07-11e4-8dc8-d342e37173ee.png)
### Translation:
This is a general "something went wrong" error.  It is usually accompanied by one of the errors/warnings addressed in adjacent pages.

### Error:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787208/c6c2d602-1a07-11e4-9666-2c18b9081cf9.png)
### Translation:
This is a CryBlend error that should be fixed in future releases.  Until then, only use the characters highlighted on the keyboard below.  **ONLY USE** letters, numbers, and underscores.  **DO NOT** use special characters of any kind in your bone names, object names, material names, or animation names **EXCEPT** underscores.

![pic](https://cloud.githubusercontent.com/assets/6201009/3787342/5f0c70e0-1a11-11e4-9ca1-44fe2cf9fd92.png)