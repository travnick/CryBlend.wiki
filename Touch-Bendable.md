The CryEngine 3 supports touch bending, the bending of vegetation as
something moves through it. This requires a special export set up that we will
be covering in this tutorial.

First of all, model the plant that you want to bend, I'm going to be doing a
fairly crude leaf set up. UV unwrap this object, and apply a material to it such
as: plant__1__leaf__physNone. __physObstruct can also be used to prevent
AI from seeing through the plant.

A bendable object requires a special object around it to detect the player's
presence so that it knows when to bend. To provide this create an Icosphere
mesh and resize and position it so it fits around your object. Set this object to
wireframe display in Blender in the Object tab of the Properties window
(under Display). Name this object physproxynocollide and give it a material
something like this: plant__2__nodraw__physNoCollide. It is crucial that this
mesh is set to __physNoCollide. UV Unwrap this object but don't bother with a texture as it won't be visible in game.

Next we need to place empties along the leaf so that the CryEngine knows
where to bend the leaf. Place an empty at the bottom of the leaf, one at the
top and one in the middle. Name these as follows: branch1_1, branch1_2,
branch1_3. branch1_1 is the one at the base of the leaf and branch1_2 is the
one in the middle and so on. If you have multiple bending parts call those
branch2_1, branch3_1, etc.

Add all the objects to a CryExportNode and do the export procedure as
shown in the previous tutorials. Export as .cgf. Open up the CryEngine 3 and
place your object into the level as a GeomEntity or via the vegetation brush,
after doing the material setup.

Congratulations on exporting bendable vegetation to the CryEngine 3! (It's a
little hard to see in static image but the leaf was definitely bending.)

More information on this topic can be found here:

http://freesdk.crydev.net/display/SDKDOC3/Touch+Bending

Note: This tutorial is for Touch Bending, there is also Detail Bending, which
will be covered later in this manual.