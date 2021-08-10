This term might be a bit confusing. In the context of this engine, an object is not a java file or java object.
Objects in Pixxel are all props used to decorate your world.
Even the player is an object!<br><br>
Object files provide the so called "root object" data.<br>
In the root object, you define a static data by setting it's values like texture, size etc.<br>
Those values are passed into a "world object", when an object is then added to the world.<br>
World Objects hold the root object information but also aditionally values like position and changes.<br>
Those world objects are then saved in the world file. So don't worry too much about them.<br><br>

Is is important to understand this section and all the properties, because you will have to create root objects
manually by adding theese type of files to the game.json.
There are a lot of techniques and uses to provide root objects.<br>
Few examples should give you an idea what's possible.<br>
Root Object Files are simple JSON files.<br>
You can find some example objects here:
> [/android/assets/local/Demo/](https://github.com/DevKevYT/Pixxel/tree/master/assets/local/Demo)

Example for the most basic object:
```json
{
  "loadType": DEFAULT,
  "id": "torch-item",
  "texturePath": "*/torch-dark.png",
  "size": {
    "x": -0.7,
    "y": -0.7
  }
}
```
Example for multiple objects in a single file loaded using a tileset:
```json
{
  "id": "tileset",
  "texturePath": "*/dungeonwalls.png",
  "loadType": "TILESET",
  "tX": 0,
  "tY": 0,
  "tW": 24,
  "tH": 24,
  "size": {
    "x": -1,
    "y": -1
  }
}
```
___
# Properties
### "id"
The id of the specific root object.<br>
Every object should have it's own, unique id. If a file causes multiple objects to load (like tilesets)
Unique id's are generated.
___
### "texturePath"
The path to the texture of the object. Usually a .png or .jpg file.
Root directory for assets is /assets/.<br>
To load textures with a path relative to the path the object file is in, use a */ at the start:<br>
`*/texture.png`
This path would represent a .png file in the same directory as the object file.
___
### "loadType"
The type of the object. The following values are accepted, otherwise DEFAULT is being used:<br>
* _DEFAULT_ Default object loading



