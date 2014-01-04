To use operators you need combination of:
* [context](http://www.blender.org/documentation/blender_python_api_2_64_9/bpy.context.html) (look for category you are working ate, Image in that case)
* [operator](http://www.blender.org/documentation/blender_python_api_2_64_9/bpy.ops.html)

Sample image opertor usage:
> override = {'edit_image': bpy.data.images['yout_image_name']}  
> bpy.ops.image.invert(override, invert_g=True)