# Sprite3
Like .sb3s, .sprite3s are glorified .zip folders. This page contains documentation about .sprite3s, in particular their .json files.

* Directory
The directory contains the raw images of all the costumes and a sprite.json. Images are stores as Scalable Vector Graphics (svgs) or Portable Network Graphics (pngs)

## sprite.json
* isStage (bool)

Is true if the sprite is the stage.

* name (string)

The name of the sprite.

* Variables (array)

An array of variables. The variables here are only local ones, aka variables for "this sprite only". They're also .md5 encrypted.

* List (array)

An array of lists. The lists here are only local ones, aka lists for "this sprite only". They're also .md5 encrypted.

* Broadcasts

Requires more research. Believed to broadcasts create by the sprite, not received ones.

* Comments
   
 Stores comment data.
      
   * blockID (string)

   The block the comment belongs to. Null if not attached to any.

   * x (int)

   The comment's x position.

   * y (int)

   The comment's y position.

   * Width (int)

   The width of the comment when not minimised.

   * Height (int)

   The height of the comment when not minimised.

   * Minimised (bool)

   Determines whether the comment is minimised. False by default.

   * Text (String)

   The text in the comment.