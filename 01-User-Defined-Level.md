In this section, we will demonstrate how to create user-defined levels in DMLab. <br/><br/>

## Introduction
To create a user-defined level, we should focus on the scripts in `lab/game_scripts/levels/` and `lab/game_scripts/factories/`. For simplicity, we will call these two types of scripts as **level script** and **factory script**, respectively. After we complete designing the level, a bazel rebuild is required if we want to use it later in python.

### Level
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
[level scripts](https://github.com/deepmind/lab/tree/master/game_scripts/levels) <br/>

### Factory
In factory scripts, we build the base of our game, including map, textures, pick up items, etc.  <br/>
[factory scripts](https://github.com/deepmind/lab/tree/master/game_scripts/factories)
<br/><br/><br/>

## Example
Create _seekavoid_arena_01_ with negative reward set.

| | original reward set | negative reward set|
|--|--:|--:|
|green apple |  1| -1|
|yellow lemon| -1|  1|

<br/>

### Prepare the required scripts
Place these [codes](https://github.com/ninetf135246/DeepMindLab-Tutorial/tree/master/01_user_defined_level) at the specific locations in the `lab/` and rebuild DMLab.
* `sk_neg.lua` under `lab/game_scripts/levels/`
* `seek_avoid_factory.lua` under `lab/game_scripts/factories/` (replace the original)
* `pickups.lua` under `lab/game_scripts/common/` (replace the original)

In `sk_neg.lua`, we tell the factory to build a _seekavoid_arena_01_ with a negative reward set by passing the variable `pu='neg'`.
When the `seek_avoid_factory.lua` start [creating API](https://github.com/ninetf135246/DeepMindLab-Tutorial/blob/bc72f082cb32e5b12250aeec0678455cbe2d7642/01_user_defined_level/seek_avoid_factory.lua#L41) for the pickup items, it will choose `pickups.defaults_neg` instead of `pickups.defaults` as its reward set. <br/><br/>
We have created another set of pickup item, [pickups.defaults_neg](https://github.com/ninetf135246/DeepMindLab-Tutorial/blob/bc72f082cb32e5b12250aeec0678455cbe2d7642/01_user_defined_level/pickups.lua#L114), for this example. However, we will not discuss how to create user-defined pickup items in this section but will go through it later. <br/><br/>


**(Desktop version only)** You may test if the scripts work fine by the following command:
```bash
# bazel run :game -- -l <level_name> -s logToStdErr=true 
bazel run :game -- -l sk_neg -s logToStdErr=true
```
<br/>

### Rebuild DMLab
We suggest people to remove the unnecessary level scripts to speedup this process.
```bash
$ bazel build -c opt python/pip_package:build_pip_package
$ ./bazel-bin/python/pip_package/build_pip_package /tmp/dmlab_pkg
$ pip install /tmp/dmlab_pkg/DeepMind_Lab-1.0-py3-none-any.whl --force-reinstall
```
Then again, you may test it via [this script](https://github.com/ninetf135246/DeepMindLab-Tutorial/blob/master/00_install_guide/test.py)
```
python test.py sk_neg sk_neg.png
```

### Result
The reward objects with positive and negative value have exchanged their appearance.
![Result](https://github.com/ninetf135246/DeepMindLab-Tutorial/blob/master/figures/exchange_reward.png)