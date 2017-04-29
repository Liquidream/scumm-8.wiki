## Introduction
The ability to switch between playable characters has been a unique feature of classic adventure games such as Maniac Mansion, Day of the Tentacle and (most recently) Thimbleweed Park.  This ability is pretty easy to replicate in SCUMM-8, as this tutorial will explain.

<img src="https://github.com/Liquidream/scumm-8/raw/media/SCUMM-8%20WIP%235.gif" width="256">

## How is it done?
The way the above feature was implemented was to create two "dummy" inventory items, which when "used", will change the `selected_actor` global property to the other Actor and set camera to follow them.  The camera system will automatically take care of performing a transition/iris effect, if the target Actor is not in the current Room.

## Dummy Inventory
Simply define two "dummy" inventory objects (with sprites of the target Actor) and "use" code that changes the `selected_actor`. 

```lua
obj_switch_tent = {		
	data = [[
		name = tentacle
		w=1
		h=1
		state = state_here
		state_here = 189
	]],
	verbs = {
		use = function(me)
			selected_actor = purp_tentacle
			camera_follow(purp_tentacle)
		end
	}
}

obj_switch_human = {		
	data = [[
		name = humanoid
		w=1
		h=1
		state = state_here
		state_here = 170
	]],
	verbs = {
		use = function(me)
			selected_actor = main_actor
			camera_follow(main_actor)
		end
	}
}
```

Then make sure to auto-add the dummy objects to all Actor inventories on within the `startup_script()` code.

```lua
-- set initial inventory (if applicable)
pickup_obj(obj_switch_tent, main_actor)
pickup_obj(obj_switch_player, purp_tentacle)
```