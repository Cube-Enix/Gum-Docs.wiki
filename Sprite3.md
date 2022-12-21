# Sprite3
Sprite3 files are suprisingly stright forward. Sprite3s are afterall just glorified zips.

* Directory
The directory contains the raw images of all the costumes and a sprite.json. Images are stores as Scalable Vector Graphics (svgs) or Portable Network Graphics (pngs)

## Sprite.json
* isStage (bool)

Very Strightforward. Is the sprite the stage? False by defualt

* name (string)

Again, very straightforward. The name of the sprite.

* Variables (array)

Variables are special. They don't store variables the sprite uses but rather local variables limited to the sprite. Global variables are aquired from the sb3 file when imported to a project. Variables are also encrypted with md5 encryption

* List (array)

As with variables, Lists are special. They store local lists limited to the sprite.Global lists are aquired from the sb3 file when imported to a project. Lists are also encrypted with md5 encryption.

* Broadcasts

Requires more research. Believed to broadcasts create by the sprite, not recieved ones.

* Comments
   
 Stores comments
      
   * blockID (string)

   The block the comment belongs to. Null if none.

   * x (int)

   The comments x position

   * y (int)

   The comments y position

   * Width (int)

   The width of the comment when not minimized.

   * Hieght (int)

   The hieght of the comment when not minimized

   * Minimized (bool)

   Determines whether the comment is minimized. False by defualt.

   * text (String)

   The text in the comment