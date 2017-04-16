## Data Definitions (Room/Object/Actor)
The following definitions should be specified within the `data` property section (string block), where it will be "unpacked" at run-time.

* **map**
  * The x1,y1 (top-left cell pos) and x2,y2 (bottom-right cell pos) of the map that should be used as the room.  
For example:
`map = {80,24,103,31}`

* **name**
  * The display name of an Object/Actor.

* **x,y**
  * Position of Object within a Room.

* **w,h**
  * Width and height (in sprite cel's) of an Object.

* **state**
  * The name of the state (which in turn, references a sprite number) to show for the object/actor.
e.g. `state=state_here`

* **trans_col**
  * The color to draw as transparent (defaults to 0 = black)

* **classes**
  * Object and Actors can have multiple classes attributed, all of which have different effects. The available classes are:
    * **class_untouchable** = Item cannot be interacted with at all
    * **class_pickupable** = Item can be picked-up into actor's inventory
    * **class_talkable** = Actor can be talked to
    * **class_giveable** = Object can be given to another Actor
    * **class_openable** = Object can be opened
    * **class_actor** = Object is an Actor (not just a normal Object)
    * **class_door** = Object is a door (will allow easy linking to other rooms using `target_door` property.

  * For example: 
`classes = { class_openable, class_door }`

* **flip_x**
  * If true, the Object' sprite will be drawn flipped on the horizontal axis.

* **use_pos**
  * States the position the selected player will walk to when object is interacted with. The available use positions are:
    * **pos_infront** = Stand in-front of object
    * **pos_left** = Stand to the left of object
    * **pos_right** = Stand to the right of object
    * **pos_above** = Stand just above the object
    * **pos_center** = Stand in center of object

  * For example: 
`use_pos = pos_left`

* **use_dir**
  * States the direction the selected player will face to when object is interacted with. The available use positions are:
    * **face_front**
    * **face_left**
    * **face_back**
    * **face_right**
  * For example: 
`use_dir = face_right`

* **repeat_x**
  * Number of times to repeatedly draw object on the x axis (useful for tiled objects, such as fences)

* **use_with**
  * If specified, then the object can be used in combination with another object.  For example: `use_with=true`

* **col_replace**
  * Allows you to specify an alternative color to one originally in room/object/actor sprites.  Useful for reusing existing content. 
  * For example: `col_replace = {5,2}`

* **lighting**
  * Specifies the lighting level to use for a given room/object/actor, from 1=Normal to 0=black (default = 1).
  * For example: `lighting = 0.75`

## Object/Actor-specific Definitions

### dependent_on
TODO: Finish this!

### dependent_on_state
TODO: Finish this!

### Verbs (func list)
TODO: Finish this!

### Init (func)
TODO: Finish this!

### Draw (func)
TODO: Finish this!

## Room-specific Definitions
TODO: Finish this!

### Objects (list)
TODO: Finish this!

### Enter (func)
TODO: Finish this!

### Exit (func)
TODO: Finish this!
