# 1.) Degenerate Faces:
Degenerate faces are faces in which 3 vertices of a face lie along the same line (see below).

**How to Find:**  To find degenerate faces, you can use the CryBlend tool 'Find Degenerate Faces' (use this tool in Object Mode with your object selected - it will select the degenerate faces and you can proceed to fix them.

**How to Fix:**  The best way is to move one of the problem vertices out of line with the others in the selected face.

**Quick Fix:**  The quick-and-dirty method to eliminate degenerate faces is to use the Shrink/Fatten tool with a small factor like .01.

![pic](https://cloud.githubusercontent.com/assets/6201009/2558906/207afdb4-b761-11e3-85a2-6ff7a547b1a9.png)

![pic](https://cloud.githubusercontent.com/assets/6201009/2558925/e9ea1536-b761-11e3-84c2-844d2324f614.png)

# Triangles:
Triangles aren't always a big deal but you should generally try to avoid them, using quads instead.  As a general rule, avoid triangles in deformable or soft-body meshes (like characters) at all costs; you don't have to worry if they are in a hard-body model like a gun as much.

How to Find:  I recommend the Mesh Lint addon.  This tool allows you to toggle the 'Triangles' option and press 'Select Mesh Lint', which will select all of the triangles in the selected geometry.  You can then proceed to fix them.  If you don't have the Mesh Lint addon, you can find

How to Fix:  Use loop cuts, knife tool, or dissolving of edges to get two triangles next to each other.  You can then dissolve the edge connecting the triangles to create a quad.  Remember, two triangles make a quad.  If you only have one triangle to work with, try using loop cuts that end up at the triangle to develop the triangle into a quad.
