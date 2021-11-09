__NOTE:__ _The following is incomplete, outdated, and is a work in progress._
Leaving this up for now due to formatting reasons.  This will be updated/re-written later.

## Index

- <a href="https://github.com/wtfsystems/wtengine/wiki/Main-Engine-Object">Main Engine Object</a>
- <a href="https://github.com/wtfsystems/wtengine/wiki/Build-Flags">Build Flags</a>
- <a href="https://github.com/wtfsystems/wtengine/wiki/Entities---Components---Systems">ECS</a>
    - <a href="https://github.com/wtfsystems/wtengine/wiki/Entities---Components---Systems#entities">Entities</a>
    - <a href="https://github.com/wtfsystems/wtengine/wiki/Entities---Components---Systems#components">Components</a>
    - <a href="https://github.com/wtfsystems/wtengine/wiki/Entities---Components---Systems#systems">Systems</a>
- <a href="#components-with-custom-functions">Components with Custom Functions</a>
    - <a href="#background--overlay">Background & Overlay</a>
    - <a href="#dispatcher">Dispatcher</a>
    - <a href="#ai">Ai</a>
- <a href="#messaging-and-commands">Messaging and Commands</a>
    - <a href="#message-format">Message format</a>
    - <a href="#examples">Examples</a>
    - <a href="#built-in-messages">Built-In Messages</a>
- <a href="#setting-up-physicsfs">Setting up PhysicsFS</a>
- <a href="#setting-up-the-renderer">Setting up the Renderer</a>
- <a href="#spawning-entities">Spawning Entities</a>
- <a href="#variables">Variables</a>

-----

## Setting up PhysicsFS

To set up [PhysicsFS](https://www.icculus.org/physfs/) and configure the engine to load from a location, call the following in your __main.cpp__ file before calling the game object:

```
wte_main::add_file_location("data.zip");
```

You can make multiple calls to load from more than one location.  That's all there is to it!

<a href="#index">Return to Index</a>

-----

Needs review

## Setting up the Renderer

The __render_manager__ requires some parameters to be set up in your __main.cpp__ file before calling the main engine object.

#### Set the arena
Set the arena size in pixels.  This is a bitmap that is used for drawing the visible game area to.  It can later be scaled up or down as necessary with the __scale_factor__ engine variable.
```
mgr::render_manager::set_arena_size(1920, 1080);
```

#### Set the title screen
Load a file to be used as the main title screen.  This will be streched to fit the display size.  If no file is provided, a black title screen will be drawn.
```
mgr::render_manager::set_title_screen("title.bmp");
```

#### Set the background
Load a file to be used as the in-game background.  If the arena size is smaller than the display size, the background will be visible.  This will be streched to fit the display size.  If no file is provided, a black background will be drawn.
```
mgr::render_manager::set_background_screen("title.bmp");
```

<a href="#index">Return to Index</a>

-----

Needs review

##  Spawning Entities

Spawning new entities while the engine is running is handled by the __spawn_manager__.  When setting up a new game, you can add functions to the __spawn_manager__ to be called later.

Adding to the spawner is done as such:
```
mrg::spawner::add_spawn(spawn_name, number_of_arguments, function)
```

Note that the number of arguments assigned must match what the calling message contains, but not counting the first argument.  For example, if the message contains a total of 6 arguments, then pass the number 5.  This is because the first argument of the message is used for searching the spawn_name value.  If a number of arguments is being passed that the __spawn_manager__ did not expect, the message will be ignored.

The function being passed is used to create the new entity and needs the following signature:

```
const entity_id&, const msg_arg_list&
```
- __const entity_id&__ - Reference to the Entity ID associated with the calling component.
- __const msg_arg_list&__ - Reference to the message arguments in vector format.

Spawning or deleting entities is then performed by passing a message.  See the section on messaging for more information.

<a href="#index">Return to Index</a>

-----

Needs review

## Variables

The variable maps are a method to dynamically create and store variables for use by the game engine.  WTEngine has two variable maps:  __game_cfg__ and __engine_cfg__.  These are stored as strings, but can be type-casted to return as specific data types.  Be careful when using these as they can return unexpected results if misused!

The __engine_cfg__ map should be used for storing configuration variables related to the engine, while __game_cfg__ is used for variables related to your game.  The __game_cfg__ map also has members for performing simple math, see it's documentation for more information.

*Registering a variable:*
```
engine_cfg::reg("display_mode=windowed")
```

*Or:*
```
engine_cfg::reg("display_mode", "windowed")
```

*Setting a registered variable:*
```
engine_cfg::set("draw_fps=1")
```

*Retrieving data as a string:*
```
game_cfg::get("score")
```

*Retrieving data as a casted type:*
```
game_cfg::get<int>("lives")
```

*Performing math:*
```
game_cfg::subtract<int>("lives", 1);
```

The messaging system can also be used to set these variables.  See the documentation page on messaging for more information.

Needs review

#### Saving data:
Both variable maps can save their data, but the functionality is different for each.

The __engine_cfg__ map saves all registered data in __settings.cfg__ and is saved/loaded with the following commands:

*Load engine config data:*
```
engine_cfg::load();
```

*Save engine config data:*
```
engine_cfg::save();
```

The __game_cfg__ map is designed to store only the registered variables you specifically tell it to save.  By default they will be saved to __game.cfg__ but this can also be changed.  When setting a new filename it becomes the active file and subsequent save commands will write to this file.  This allows you to store seperate data into different files.

*Setting a save file:*
```
game_cfg::set_game_cfg_file("my_save.cfg")
```

*Clearing old saved data:*
```
game_cfg::clear_save();
```

*Saving data:*
```
game_cfg::save("hiscore");
```

Needs review

#### Engine Config Variables Created by the Engine:

| Name | Defined In | Description |
| ---- | ---------- | ----------- |
| draw_fps | wte_main.hpp | 0 = don't draw FPS, 1 = draw FPS |
| display_mode | wte_display.hpp | windowed or windowed_full_screen  |
| scale_factor | wte_display.hpp | Scale factor for drawing the arena |
| vsync | wte_display.hpp | 0 (default) = Use gfx driver settings, 1 = on, 2 = off |
| main_vol | audio_manager.hpp | The main volume level (0.0f - 1.0f) |
| mixN_vol | audio_manager.hpp | The volume level of individual mixers (N = 1 - 4) (0.0f - 1.0f) |
| set_a_key_KEY | wte_input_map.hpp | Set A key bind (KEY = key to bind) |
| set_b_key_KEY | wte_input_map.hpp | Set B key bind (KEY = key to bind) |
| joy_ACTION | wte_input_map.hpp | Joystick input binding (ACTION = joystick action to bind) |

<a href="#index">Return to Index</a> | <a href="#what-the-engine">Top of Page</a>
