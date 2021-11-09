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
