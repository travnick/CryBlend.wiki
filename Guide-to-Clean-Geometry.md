# 1.) Degenerate Faces:
* Degenerate faces are faces in which 3 or more vertices of a face lie along the same line.  Degenerate faces have zero area because the area cannot be calculated for the face.

* **How to Find:**  To find degenerate faces, you can use the CryBlend tool 'Find Degenerate Faces' (use this tool in Object Mode with your object selected - it will select the degenerate faces and you can proceed to fix them.

* **How to Fix:**  The best way is to move one of the problem vertices out of line with the others in the selected face.

* **Quick Fix:**  The quick-and-dirty method to eliminate degenerate faces is to use the Shrink/Fatten tool with a small factor like .01.

# 2.) Non-Manifold Geometry:
* Faces that share the same edges and vertices (essentially two faces which share the same space).
* Three or more faces share the same edge on an object
* Two or more faces share the same vertex, yet they share no edge
* Two or more adjacent faces have opposite normal directions

# 3.) Triangles:
* Triangles aren't always a big deal but you should generally try to avoid them, using quads instead.  As a general rule, avoid triangles in deformable or soft-body meshes (like characters) at all costs; you don't have to worry if they are in a hard-body model like a gun as much.

* **How to Find:**  Use the Mesh Lint add-on.  If you don't have the add-on, you can find triangles in EDIT mode by deselecting all faces in your mesh and selecting 'Select --> Select Faces by Sides' and then in the 'Select Faces by Sides panel that appears in the toolbar at the left choose 3 for the number of sides.  This will select all 3-sided faces (or triangles).

* **How to Fix:**  Use loop cuts, knife tool, or dissolving of edges to get two triangles next to each other.  You can then dissolve the edge connecting the triangles to create a quad.  Remember, two triangles make a quad.  If you only have one triangle to work with, try using loop cuts that end up at the triangle to develop the triangle into a quad.

* **Quick Fix:**  This may or may not eliminate your triangles.  In EDIT mode, select your mesh and select 'Mesh --> Faces --> Tris to Quads'.  If this doesn't fix your problem, try some of the techniques recommended in the 'How To Fix' section above.