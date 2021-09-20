# Getting Started

## Requirements
In order to use SCUMM-8, you will need your own copy of the [PICO-8 Fantasy Console](https://www.lexaloffle.com/pico-8.php) in order to run it and to export your own game creations.

## First Steps
If you want to start building your own SCUMM-8 game, I'd recommend you download a copy of the [Template cart](https://github.com/Liquidream/scumm-8/blob/master/dist/template.p8) as a starting point to see how it all works. 

This cart contains an example room, object and actor and includes the "minified" SCUMM-8 engine code (in a separate tab) that makes it all work.  Then simply replace the sample game config with your own game content (rooms, objects, actors, graphics, music, etc.). 

For a more advanced example, check out the code to the SCUMM-8 [Demo Game](https://github.com/Liquidream/scumm-8/blob/master/dist/game.p8) cart.

For documentation of the functions and features available, please see the [SCUMM-8 API Reference](https://github.com/Liquidream/scumm-8/wiki/SCUMM-8-API%3A-Basics).

At some point, you will likely hit the limits of PICO-8's max compression size (and/or character count).  
For this, I highly recommend Dan Sanderson's [picotool](https://github.com/dansanderson/picotool). Specifically, the **luamin** function, which minifies Lua code.

**NEXT:** [[Basic Principles of SCUMM-8...|SCUMM 8 API: Basics]]

![SCUMM-8](http://i.imgur.com/LO57HFN.gif) 