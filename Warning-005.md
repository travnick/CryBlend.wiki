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