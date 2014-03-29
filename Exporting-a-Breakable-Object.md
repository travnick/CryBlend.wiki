A destroyable static object is an object that is one piece when it is in use in
the game, until it receives a certain amount of damage at which point it
switches to a number of pre-broken debris pieces and falls apart. This is done
using separate specially named objects in the .blend file. One object is called
the main and this is the object that is used before the object is damaged, the
debris parts are called the remain, which are spawned after the object takes a
certain amount of damage.

For this tutorial I will assume you have read the previous tutorial, it is
recommended you read it as I will gloss over some things in this tutorial
because they were covered in that one.

First of all, open Blender, model your unbroken object and name it main. I
will be modeling a simple black plastic board. Create a new folder called
board and into it save your Blender file as board.blend.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559520/b11b59ae-b77f-11e3-9382-601a52b6b26c.png)

Now duplicate this object with shift-D and right-click to leave the duplicate
in exactly the same position. Open the duplicate in edit mode and select parts
of it and use the P key to separate them from that mesh. This will split of
sections of your mesh as completely separate objects. I've made a jagged cut
along my mesh and separated it into two objects.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559521/b123cc38-b77f-11e3-97de-09e7a9deae68.png)

Name these parts remain_01, remain_02, etc. for however many parts you
have. Make sure that you make faces along the sides of the cut, it's easy to
forget these and you'll be able to see into the model if you forget them.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559522/b1271ec4-b77f-11e3-95e1-54294f48275d.png)

Add materials to your object and UV-unwrap it onto a texture as shown in the
last tutorial, again I will be using a black image for simplicity and two
materials named:

board__1__intact__physDefault  
board__2__broken__physDefault

The first material will be applied to the main object and the other to the
remain. There is no special naming convention for materials in destroyable
objects.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559523/b128a26c-b77f-11e3-9611-2400dc505d8f.png)

Select all your objects and select Add CryExportNode from the Cryblend
menu. Enter the name you wish your .cgf to have and create the group.

Next you need to add User Defined Properties to each of the parts and the
main body so the engine will know what kinds of physical properties you
would like them to have. Select a single part and in the Cryblend menu go to:
Add Custom Properties>Add JOINTED (pre-broken) BREAKABLES
properties and add a mass=value and density=value. These properties appear
at the bottom of the properties window Object tab under Custom Properties.
Set the density and mass values as desired and repeat for each of the remain
objects. Also do this for the main object.

Export the .dae, run the resource compiler and do materials as shown in the
previous tutorial, you should now have a folder containing the following:

board.blend  
board.dae  
board.cgf

board.mtl  
board.tif  
board.dds

and also possibly:

board.blend1  
board.blend2  
board.dae.rcdone

Create a new folder somewhere inside the CryEngine3\Game\Objects
directory such as CryEngine3\Game\Objects\props\board\ and move your
.dds, .mtl and .cgf into that folder. Now open the CryEngine 3 Sandbox
Editor. Use the material editor to link your .mtl file to your .dds file as shown
in the last tutorial. Next from the rollup bar select the Entity button and
spawn a DestroyableObject entity. DestroyableObjects can be found under
the physics tab. Place it into the level and in it's properties on the right hand
side set it's model to be your board.cgf model.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559524/b1293506-b77f-11e3-9c7e-8030e80beade.png)

Under the health tab in the properties window, untick invulnerability and set
the health as you desire, when you spawn into the level and shoot the object,
it should eventually break.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559525/b12df8f2-b77f-11e3-98c1-af9b21b3fc8d.png)

Congratulations you have made a destroyable object for the CryEngine 3!

For more advice on this topic, use this link:
http://docs.cryengine.com/display/SDKDOC3/Breakable+Assets

Note: If the breaking of your object causes lag you can create physics proxies
for your objects by parenting another object to them called
$physics_proxyXX, where the XX is a number to differentiate it from other
physics proxies. This object has a more simple mesh which is used for
physical collision in the place of the normal mesh. For this setup the material
on the normal mesh should be set to __physNone not __physDefault and the
material on the physics proxy object should be __physProxyNoDraw.