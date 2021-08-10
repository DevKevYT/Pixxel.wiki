Every world you create for your game is saved in a separate file.
The [Game File](https://github.com/DevKevYT/Pixxel/wiki/The-Game-File) will automatically keep track<br>
of all your world file locations and will also verify them at startup.<br>

But you still may want to add or remove world files to your game file manually.<br>
Take a look [here](https://github.com/DevKevYT/Pixxel/wiki/The-Game-File) for more information.
___
This file is saved in a compact JSON format.
You can see the directions of your world files in the game file<br>
or look at some examples under
> [/assets/local/worlds/](https://github.com/DevKevYT/Pixxel/tree/master/assets/local/worlds)

Example:
```json
{
"scl": :0.02,
"sizeX":5,
"sizeY":5,
"viewport":{
   "rd":2,
   "x":705.0604,
   "y":490.0643,
   "zoom":0.3,
   "focus": "player",
   "smooth": 0.1,
   "edge": true
},
"chunks":[]
```
___
The example only contains the most important values you "might" want to modify manually.<br>
The chunk array holds all the chunks and the world objects on it, aswell the object behavior variables and scripts.
## Default Properties
### "scl"
The scale of your world.
Default is 1.<br>
Important for some box2d tweaking but for simple projects the scale can be 1.<br>
The so term "normalized" coordinates which you might encounter means the coordinates
are scaled to the default world scale 1.<br>
 
___
### "sizeX", "sizeY"
The size of your world in chunks.
One chunk consists of a 5x5 tile grid.<br>
___
### "viewport"
The viewport contains all important information of the current camera state.
  ### "rd"
  The render distance in chunks from the camera position.<br>
  A render distannce of 2 would mean that 2 chunks in every direction will get rendered,
  resulting mostly in a 4x4 chunk grid being rendered.<br>
  Use 0 or -1 to render all chunks in the world everywhere.
  ### "x", "y"
  The x and y position of the camera.
  These coordinates are normalized.
  ### "zoom"
  The zoom of the camera
  ### "focus"
  The id of the focused object.<br>
  Mostly the id would be player, if the player object has the id "player".<br>
  If no object with the given id is found, this value gets ignored and will show an error in the console.
  ### "smooth"
  Basically describes how smooth the camera should move to the focused object.<br>
  The smaller the value, the slower and smoother the camera moves towards the focused object.<br>
  A value of 1 would instantly focus the object without moving.<br>
  0.001 = Crazy slow<br>
  1 = Instant<br>
  If higher than 1, the value if changed to 1.
  ### "edge"
  If the camera should detect the world edges and stop.
  
 
