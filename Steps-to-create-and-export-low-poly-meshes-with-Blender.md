These are the steps to generate meshes to be used with the drake-designer, gazebo and SCS. It assumes that meshes have been already modelled, mapped and texturized in Blender, but any other 3D package capable of exporting in obj and dae should do the job.

## Tips for models and textures
* Don't change model position, orientation and scale if using provided CAD model
* Textures in Drake-designer support alpha channel, it's useful to create complex holes in the mesh without modelling them.
* Alpha channel doesn't seem to be supported in SCS and transparent pixels get the colour of the background stored in the png file. A suitable colour would be a ligh gray (e.g. RGB: 160,160,160). To store the background colour using gimp:
    * pick the desired colour for the background
    * in the png export options select save background colour and deselect save colour values from transparent pixels.

## Suggested folder structure
* ```blender_meshes/<body_part_subfolder>``` for blend mesh files
* ```meshes/<body_part_subfolder>``` for obj, dae and vtp mesh files
* ```materials/textures``` for png texture files

## Export for Drake-designer
1. Export the mesh in obj format from Blender into ```meshes/<body_part_subfolder>``` with the following options:
    * Y forward
    * Z up
    * Selection only
    * Apply modifiers
    * Write normals
    * Include UVs
    * Triangulate Faces
    * Deselect all other options
2. Copy the texture in ```materials/textures```
3. Copy the [convertOBJ.py](https://github.com/openhumanoids/val_description/blob/develop/model/meshes/convertOBJ.py) script into ```meshes/<body_part_subfolder>``` and run it from there

    ```
    python convertOBJ.py <mesh.obj> ../../materials/textures/<texture.png>
    ```
    It will create a mesh.vtp file in the meshes folder
4. Copy both obj and vtp files into ```<model_folder (e.g. val_description)>/model/meshes/<body_part_subfolder>``` and the texture file into ```<model_folder (e.g. val_description)>/model/materials/textures```



