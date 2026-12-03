# RenderClonkAddon
An add-on for Blender 3.0+ to produce graphical assets for the game [LegacyClonk](https://forum.clonkspot.org/t/legacyclonk-364-is-here-community-update-for-clonk-rage/1372) and [Clonk Rage](http://www.clonk.de/cr.php?lng=de). 
It can import meshes/animations of Clonks and it contains a spritesheet renderer which can render things like Clonks, buildings, vehicles (etc.) and export them directly to these games. [Feature Video](https://www.youtube.com/watch?v=XdD8F05txps&ab_channel=robinhohni)

<img width="960" height="595" alt="RenderClonksBanditPreview" src="https://github.com/user-attachments/assets/10cd411a-598b-4e11-9736-8c977229e920" />

## Assets

There is another repository that contains Clonk Assets https://github.com/RoboClonk/RenderClonkAssets with improved animations among other things. The add-on can import them directly.

## Examples

There is an [Examples Release](https://github.com/RoboClonk/RenderClonkAddon/releases/tag/Example) containing several example files that demonstrate the add-on.



## Installation
1. Go to the releases to get the latest stable version of the addon
or download the repository directly as zip-file. You don't need to unzip the addon after you downloaded it
2. Install the addon like any other blender addon:

	a. Start Blender and navigate to 'Edit->Preferences...' then Select the tab 'Add-ons' in the new Window
<img src="https://github.com/RoboClonk/RenderClonkAddon/blob/main/TutorialPictures/Preferences.png" width="300">
	b. Click on 'Install...' at the top right corner and browse to the zip-file via the filebrowser of Blender
<img src="https://github.com/RoboClonk/RenderClonkAddon/blob/main/TutorialPictures/AddonList.png" width="400">
	c. Make sure the addon appears in the list and the checkbox on the left is checked.
<img src="https://github.com/RoboClonk/RenderClonkAddon/blob/main/TutorialPictures/RenderClonkEnabled.png" width="500">

3. The addon can be found in the 3D View inside the properties panel (Open with 'N'). There is a Tab called Render Clonk
<img src="https://github.com/RoboClonk/RenderClonkAddon/blob/main/TutorialPictures/AddonTab.png" width="350">

4. From there you can import Clonk meshes and animations as well as render spritesheets for them.




## Your own Clonk content files

If you have your own content files and want to import them with the add-on, your folder structure should look like this: 

```python
     Clonk Content
           |
------------------------
|          |           |
Clonks     Actions     Tools
|
Textures
```

A few notes on this:
- The folder containing meshes should also contain a folder containing the face textures of the Clonks like FaceGob.png or the addon can't find and apply the textures on import. You can of course add these textures later manually or use different ones. I added new face textures in the [Examples Release](https://github.com/RoboClonk/RenderClonkAddon/releases/tag/Example) as well, which you can use.

* You can name these folders differently
* You can put everything in one folder (except textures, as mentioned) 
* You can add new folders

BUT the hierarchy should stay flat (don't use subfolders) otherwise the addon will not find actions or tools that belong to your meshes. I don't use recursive search in this addon to prevent it from accidentally searching through your entire file system.

AND you only need this for importing the meshes/tools/animations. All the necessary information will be saved inside the blend-file with the addon. :)





