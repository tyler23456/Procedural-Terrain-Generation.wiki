Welcome to the Procedural-Terrain-Generation wiki!

#Uses of this generator
* Developers that need a quick and easy terrain generator that is truly procedural, meaning that it quickly generates chucks of terrain around the specified player at runtime.
* The download already contains a setup scene that will allow the user to journey through the generator using the mouse position and WSAD keys during gameplay.

#How it works
* The generator uses several iterations of unity's built-in perlin noise function to create hills, mountains and finer details.  It then populates the terrain with layers(terrain ground textures), details (grass) and trees all based on specified slope ranges.  
* NOTE: Currently, this download does not contain any prefab terrain assets.  It contains folders which you can place your own assets in.  These assets will automatically be used by the generator once placed in the correct folder.  The generator will still work even without any assets.

##The following images are from the current version of the terrain generator that is using user assets.
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/pic1.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/pic2.png)

##The following images are from older versions of the terrain generator, which will require some value manipulation in the code to achieve. 
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail11.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail20.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail22.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail23.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail24.png)

##The following videos showcase the generator in action.  The first video generates terrain without any assets, while the second one contains user assets.
* [https://www.youtube.com/watch?v=6KuTQcIwJwY&t=37s](https://www.youtube.com/watch?v=6KuTQcIwJwY&t=37s)
* [https://www.youtube.com/watch?v=X9jiuh2B890](https://www.youtube.com/watch?v=X9jiuh2B890)