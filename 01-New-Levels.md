In this section, we will demonstrate how to create user-defined levels in DMLab. <br/><br/>

## Introduction
To create a new level, we should focus on the scripts in `lab/game_scripts/levels/` and `lab/game_scripts/factories/`. For simplicity, we will call these two types of scripts as **level script** and **factory script**, respectively. After we complete designing the level, a bazel rebuild is required if we want to use it later in python.

### Level
[level scripts](https://github.com/deepmind/lab/tree/master/game_scripts/levels) <br/>
In level scripts, we specify which factory we want to use as the base of our level. <br/>
Take `lab/game_scripts/levels/seekavoid_arena_01.lua` for example:
```lua
-- use lab/game_scripts/factories/seek_avoid_factory.lua as the base
local factory = require 'factories.seek_avoid_factory' 

-- pass variables into the factory to build a game
return factory.createLevelApi{
    mapName = 'seekavoid_arena_01',
    episodeLengthSeconds = 20,
    camera = {250, -100, 900},
}
```

### Factory
[factory scripts](https://github.com/deepmind/lab/tree/master/game_scripts/factories) <br/>
In factory scripts, we build the base of our game, including map, textures, pick up items, etc. <br/><br/>

## Example
We will demonstrate how to create `seekavoid_arena_01` with negative reward set.

| | original reward set | negative reward set|
|--|--:|--:|
|green apple |  1| -1|
|yellow lemon| -1|  1|

[codes](https://github.com/ninetf135246/DeepMindLab-Tutorial/tree/master/01_new_levels)
TBD

### Rebuild DMLab 
TBD