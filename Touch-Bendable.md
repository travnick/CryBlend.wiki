The CryEngine 3 supports touch bending, the bending of vegetation as
something moves through it. This requires a special export set up that we will
be covering in this tutorial.

First of all, model the plant that you want to bend, I'm going to be doing a
fairly crude leaf set up. UV unwrap this object, and apply a material to it such
as: plant__1__leaf__physNone. __physObstruct can also be used to prevent
AI from seeing through the plant.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559657/66da2310-b785-11e3-9945-278316fe2f22.png)

A bendable object requires a special object around it to detect the player's
presence so that it knows when to bend. To provide this create an Icosphere
mesh and resize and position it so it fits around your object. Set this object to
wireframe display in Blender in the Object tab of the Properties window
(under Display). Name this object physproxynocollide and give it a material
something like this: plant__2__nodraw__physNoCollide. It is crucial that this
mesh is set to __physNoCollide. UV Unwrap this object but don't bother with a texture as it won't be visible in game.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559658/66f248e6-b785-11e3-9046-bd2a92e56b5f.png)

Next we need to place empties along the leaf so that the CryEngine knows
where to bend the leaf. Place an empty at the bottom of the leaf, one at the
top and one in the middle. Name these as follows: branch1_1, branch1_2,
branch1_3. branch1_1 is the one at the base of the leaf and branch1_2 is the
one in the middle and so on. If you have multiple bending parts call those
branch2_1, branch3_1, etc.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559661/66f4b310-b785-11e3-942c-6b66bab69116.png)

Add all the objects to a CryExportNode and do the export procedure as
shown in the previous tutorials. Export as .cgf. Open up the CryEngine 3 and
place your object into the level as a GeomEntity or via the vegetation brush,
after doing the material setup.

![pic](https://cloud.githubusercontent.com/assets/6201009/2559660/66f4a4ba-b785-11e3-9cd9-4a41575d2ea3.png)
![pic](https://cloud.githubusercontent.com/assets/6201009/2559659/66f2d586-b785-11e3-944e-1f90aeba992b.png)

Congratulations on exporting bendable vegetation to the CryEngine 3! (It's a
little hard to see in static image but the leaf was definitely bending.)

More information on this topic can be found here:

http://freesdk.crydev.net/display/SDKDOC3/Touch+Bending

Note: This tutorial is for Touch Bending, there is also Detail Bending, which
will be covered later in this manual.