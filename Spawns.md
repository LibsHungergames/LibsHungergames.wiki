Spawn Configuration
====================
The spawn configuration file can be found in `spawns.yml` in the hungergame's world folder. 
You may also use `spawns.yml` with [pregenerated maps](Maps) by putting it in the Map's world-folder.

## Format
`spawns.yml` may contain multiple spawns, each with its own name. The spawn's main is used as the key for a YAML object describing the spawn.
These spawn locations may be inexact, as the plugin will calculate
### Spawn Object
- **x** - The x coordinate of the spawn
- **y** - The y coordinate of the spawn
- **z** - The z coordinate of the spawn
- pitch - The pitch the player should have when he spawns _(Optional)_
- yaw - The yaw the player should have when he spawns _(Optional)_
- radius - The radius to search around the estimate for the actual spawn location _(Optional)_
- height - The height to search around the estimate for the actual spawn location _(Optional)_

## Example
````yaml
best_spawn:
  - x: 12
  - y: 100
  - z: -89
  // Notice how you don't have to specify pitch or yaw
evil_spawn:
  - x: 40
  - y: 12
  - z: 16
  - pitch: 100
  - yaw: 100
  // Search radius and height have the default values here
estimated_spawn:
  - x: -58
  - y: 89
  - z: 198
  // Tell the plugin to search really hard for a spawn loccation
  - height: 100
  - radius: 30
````