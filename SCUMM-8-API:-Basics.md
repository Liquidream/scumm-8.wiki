## Room Design
* "Walkable" tiles
For a sprite tile to be deemed "walkable", you must set the Flag 0  
(see below).  
* Otherwise the selected player will not be able to navigate a path to the tile when used in a room's map.

![](http://i.imgur.com/rUjLcck.png)

## "Packed" Data Definitions (Room/Object/Actor)
To save on Tokens in PICO-8, most of the properties for Rooms/Objects and Actors (and should) be specified within the `data` property (string block), where they will be "unpacked" at run-time.  

If you require a property to have a dynamic/calculated value at startup, then simply declare it as a normal property (e.g. outside of the "packed" data).
