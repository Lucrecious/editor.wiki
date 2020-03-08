Spawners are just entities that will create the characters within the game. Spawners are not the actual character but rather hints and information about when, where and how to spawn the character within the game.

#### Character Spawners
Character Spawners add generic characters to the game. These spawners can be customized to allow for continuous spawning or unique spawning. You can set how often it respawns among other things.

### Properties
- [ ] `character` - what the spawner is spawning
- [ ] `time` - how long it takes for the character to spawn, the initial spawn is immediate
- [ ] `mode` - when the spawner is spawning (ONCE, UNIQUE, CONTINUOUS)
  - [ ] `once` - only allows the spawner to spawn the character once. Once the character is dead it will never spawn again, does not consider `time` for obvious reasons
  - [ ] `unique` - only allows the character to spawn once its previously spawned character is dead, the respawn timer only begins when the previous character is dead
  - [ ] `continuous` - allows the character to spawn continuously without regard on whether the previous spawnee has died. Once a character is spawned in this mode, the respawn timer begins immediately

#### Player Spawner
The Player Spawner is special in the sense that its properties are immutable and works differently from all other spawners. In fact, its type cannot be changed and it can be only be added as a template. i.e. `add spawner as player`. The Player spawner only spawns the Player character and only if the Player has not already been spawned. The Player spawner only really defines the default location of the Player character for the editor's on-the-fly level testing.