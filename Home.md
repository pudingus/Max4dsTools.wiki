## Installation
Extract the downloaded files in `C:\Program Files\Autodesk\3ds Max 2020\scripts` and restart 3ds Max.

3ds Max 2009 or newer required  
Because of a bug in 3ds Max, skinned meshes are broken in Max 2012, 2013 and 2014

## How to use
There should be a "Mafia 4ds Import/Export" rollout in the utility panel.   
The utility rollout can be closed - to open it again click the MAXScript button in the utility panel a select it from the dropdown.

### Textures
To see textures for imported models, you need to setup texture paths.  
Hit Customize in the top menu > Configure Project Paths > External files. And there add your Mafia "maps" folder.

The exporter supports following material types: `4ds Material v4`, `Standard` and `Physical Material`

### Creating lods
Put the lower detailed under the main mesh parent and add a `$lod` prefix and preferably a number.  
i.e. `$lod1 whatever` or `$lod2` or `$lod03_whatever`. Lods are sorted alphabetically by name.  

![](https://user-images.githubusercontent.com/39903631/85702801-0b31d980-b6df-11ea-9771-821c6789f70f.png)  
You can set the fade distance for each lod using the 4ds Parameter editor from the utility.  

Lods don't need to be in layers and don't need to be hidden.

### Creating sectors
Create a mesh with faces facing inwards and add a `sector` prefix i.e. `sector chodba1`  
Create a polygon mesh with single polygon to create a portal and prefix it with `$portal` and put it under the sector  
[**Creating a basic room (sectors)**](https://github.com/pudingus/mafia-4ds-import-export/wiki/Creating-basic-room-(sectors))

### Creating billboards 
Create a mesh.
Open 4ds Parameter Editor from the utility.
Click "Add" to add parameters and set "Object type" to Billboard

### Creating skinned meshes
You need to set Bone affect limit to 2 in the Skin modifier for correct export.  
![2020-07-29_12-52-12_3dsmax](https://user-images.githubusercontent.com/39903631/88798140-baf9db80-d1a4-11ea-97e0-359c81ec282f.png)  
This is set automatically for imported meshes.

Mafia supports two bones per vertex but only for the bones that are directly connected - one weight for child bone, one for parent bone. If your weights are on bones that are not connected, the exporter will guess: If the bones are related - bone is ancestor of another, it will assign it to the descendant and its parent. If they are not, the greater weight will be assigned.
