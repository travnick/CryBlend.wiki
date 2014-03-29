LODs (or Levels Of Detail) are different versions of the same object at
different levels of quality intended for viewing at different distances. For
instance LOD0 is the LOD displayed at close ranges when the object needs to
be high quality as it is right next to the player, where as LOD3 might be a
much much lower polygon count object designed to be seen from hundreds of
meters away.

First of all, open Blender and make your mesh, apply a texture and materials
to the object as shown in the earlier tutorials. Save them all into a project
folder as shown before also.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559567/8d92a3b4-b781-11e3-80ba-2b2a0057e4e7.png)

Then make two worsened versions of it, you can do this by hand or you can
use the decimate modifier to quickly decrease the polygon count of an object
(make sure you apply the modifier before export however). The worsened
versions should be completely separate objects. I advise making a mesh
object with only one object to it as issues may arise with LODs and multiple part objects.

Here is my object and it's LODs (I've moved the LODs out to the side so they
can be seen for the picture but they should all be kept centered on the origin
with the same object center).

![pic](https://cloud.githubusercontent.com/assets/6201009/2559568/8d9b87f4-b781-11e3-9efe-c52c871f74f9.png)

The objects must be named specially for the engine to recognize that you
wish for them to be LODs. The first mesh should have a normal name, I'm
calling mine monkey because I'm using the suzanne head. The slightly worse
model should be called $lod1 and the much worse one called $lod2. You can
have as many of these as you like up to a total of 6 LODs. You must then add
all of your LODs and the original object (called LOD0) to a CryExportNode
group as shown before. Each one of the LOD objects must be parented to the
original object in order for the CryEngine to recognize them as LODs.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559569/8d9c1b24-b781-11e3-8467-67b5556bc68e.png)

Export the object as shown previously and place it into the
CryEngine3\Game\Objects\. Spawn the object in the level as a GeomEntity
by selecting GeomEntity from the Rollup Bar and then selecting your object's
.cgf file. Move the camera towards and away from the object, you should see
the object 'pop' as it transitions from one mesh to a lower or higher quality
one.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559570/8d9f41c8-b781-11e3-84aa-f4f6d48ac09d.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/2559571/8d9f73e6-b781-11e3-8edb-cd1babda4a1f.png)

Congratulations you have successfully managed to import an object with
LODs in the CryEngine 3, this can be combined with most other types of
objects. For more advice on this topic, use this link:

http://freesdk.crydev.net/display/SDKDOC3/Creating+LODs

Note: LODs for characters are set up a little differently, this will be discussed
in a later tutorial. It is not required that the LODs all use the same materials,
but it is recommended, you can apply different materials as we did in the
breakable objects tutorial if you wish.