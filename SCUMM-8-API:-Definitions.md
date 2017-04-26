## Common Properties
The following properties can apply to Object, Actor and Room definitions.
### Properties
* **trans_col**
  * The color to draw as transparent (defaults to 0 = black)

* **col_replace**
  * Allows you to specify an alternative color to one originally in room/object/actor sprites.  Useful for reusing existing content. 
  * For example: `col_replace = {5,2}`

* **lighting**
  * Specifies the lighting level to use for a given room/object/actor, from 1=Normal to 0=black (default = 1).
  * For example: `lighting = 0.75`


## Object/Actor-specific Definitions
The following properties can apply to Object and Actor definitions.
### Properties
* **name**
  * The display name of an Object/Actor.

* **x,y**
  * Position of Object within a Room.

* **z**
  * The z/depth pos of Object within a Room (useful for forcing objects to appear in-front/behind others)
  * The z-plane system in SCUMM-8 is from -64 to 64 
    * (with the `map` being drawn at plane 0)
  * (Defaults to same as `y` pos)

* **w,h**
  * Width and height (in sprite cel's) of an Object.

* **state**
  * The name of the state (which in turn, references a sprite number) to show for the object/actor.
e.g. `state=state_here`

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

* **use_with**
  * If specified, then the object can be used in combination with another object.  For example: `use_with=true`

* **dependent_on / dependent_on_state**
  * Makes this object's state dependent on a particular state of another object.  For example, a can of Pepsi inside a refrigerator. If the door is closed, the Pepsi would not be visible or touchable. The Pepsi is dependent on the refrigerator door being open.

Code example:
```lua
dependent_on = obj_fridge_door,
dependent_on_state = "state_open",
```

* **repeat_x**
  * Number of times to repeatedly draw object on the x axis (useful for tiled objects, such as fences)

### Verbs (func list)
The `verbs` property allows you to specify a list of functions for each verb that the object supports.  When a user chooses a verb from the UI and clicks on the object, the defined function will be executed.

For example:
```lua
verbs = {
  walkto = function(me)
    come_out_door(me, obj_front_door)
  end,
  open = function(me)
    open_door(me, obj_front_door)
  end,
  close = function(me)
    close_door(me, obj_front_door)
  end
}
```

### Scripts (list)
Allows you to specify a list of functions that are specific to a given object, actor or room.  These scripts can then either be called directly (synchronously) or run asynchronously via the `start_script()` function.

For example:
```lua
scripts = {
  anim_fire = function()
    while true do
      for f=1,3 do
        obj_fire.state = f
        break_time(8)
      end
    end
  end
}
```

### Init (func)
(OPTIONAL) 
If specified, the `init()` function will be called on start-up, and allows for further object initialisation to be performed.

For example:
```lua
init = function(me)  
  me.target_door = obj_hall_door_library
end
```

### Draw (func)
(OPTIONAL) 
If specified, the `draw()` function will be called during the draw process, overriding any specified `state` property(s).  This is useful if an object is dynamic or difficult to achieve with sprites alone.  Such as circles, lines, particles, etc. 

For example:
```lua
draw = function(me)
  -- switch transparency
  set_trans_col(8, true)
  -- draw stairs (using pico-8 standard map function)
  map(56,23, 68,52, 6,1)
end,
```

## Room-specific Definitions

### Properties
The following properties only apply to Room definitions.
* **map**
  * The x1,y1 (top-left cell pos) and x2,y2 (bottom-right cell pos) of the map that should be used as the room.  
For example:
`map = {80,24,103,31}`

### Objects (list)
Specifies the list of objects (variables) that should exist in this room.  If objects are not added to a Rooms `objects` list, they will not be drawn.

For example:
```lua
objects = {
  obj_library_door_hall,
  obj_lightswitch,
  obj_fire
},
```

### Enter (func)
If specified, the code within the `enter` function will be executed every time the room is "entered".  Therefore, if you only want the code run once, you'll need to set a flag and check for it.

For example: 
```lua
enter = function(me)
  -- animate fireplace
  start_script(me.scripts.anim_fire, true) -- bg script
end,
```

### Exit (func)
If specified, the code within the `exit` function will be executed every time the room is "exited".  Therefore, if you only want the code run once, you'll need to set a flag and check for it.

For example: 
```lua
exit = function(me)
  -- pause fireplace while not in room (to save cpu)
  stop_script(me.scripts.anim_fire)
end,
```

## Actor-specific Definitions
The following properties only apply to Actor definitions.

### Properties

* **idle**
  * A list of sprite numbers to use for when the Actor is just standing (e.g. not walking, etc.).  There should be four items specified; one frame for each possible face direction.

For example: 
```lua
-- (face front, left, back, right)
idle = { 193, 197, 199, 197 }
```
* **talk**
  * A list of sprite numbers to use as an overlay for when the Actor is talking (e.g. to show mouth in open position).  There should be four items specified; one frame for each possible face direction.
  * **NOTE**: The position of the talk sprite overlay is currently hard-coded to be the 2nd sprite down (e.g. 8 pixels) from the top of the Actor.  This will be customizable in the next release.

For example: 
```lua
-- (talking front, left, back, right)
talk = { 218, 219, 220, 219 }
```

* **walk_anim_side / walk_anim_front / walk_anim_back**
  * A list of sprite numbers to animate the Actor when walking in a particular direction.  
  * **Note:** The ``walk_anim_side`` property should be drawn facing *right*. Actor's sprite will be automatically flipped when walking left.

For example: 
```lua
walk_anim_side = { 196, 197, 198, 197 }
walk_anim_front = { 194, 193, 195, 193 }
walk_anim_back = { 200, 199, 201, 199 }
```

* **walk_speed**
  * The speed that the Actor can move (e.g. distance moved, in pixels, per frame).

For example: ```walk_speed = 0.6```

* **frame_delay**
  * The amount of frames to display the current Actor's current sprite frame.  Used to control the speed of animations (e.g. walking animation, etc.)

For example: ```frame_delay = 5```

* **face_dir**
  * States the direction the selected player should be facing in. The available use positions are:
    * **face_front**
    * **face_left**
    * **face_back**
    * **face_right**
  * For example: 
`face_dir= face_right`

## Useful Information
### "Packed" Data Definitions (Room/Object/Actor)
To save on Tokens in PICO-8, most of the properties listed above can (and should) be specified within the `data` property (string block), where they will be "unpacked" at run-time.  If you require a property to have a dynamic/calculated value at startup, then simply declare it as a normal property (e.g. outside of the "packed" data).