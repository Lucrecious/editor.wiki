Regions are visual representations of in-game space being taken up. For example, you may create a region to specify an area of land or water. You do this by setting a Tileset that's available in its Tileset Set. Regions may interact with each other in cases wherein you're merging pieces of land masses together.

Regions are always locked to the grid in translation and scale. Regions may add or subtract Tilesets.

### Properties
- [ ] texture - adds collision and the texture for the land (sound of things hitting it, footsteps mostly)
- [x] tileset - sets the tileset for the region, it adapts to the tilesets already on the map for nice transitions
- [ ] mode - ADD or SUBTRACT, add means it will add tiles to the tilemap of the tileset while subtract will remove tiles that are the given tileset

### To-do
#### Regions
- [ ] Regions are specific to TileSet Sets.
- [x] Allow Tileset to be set on a Region
- [ ] Allow deletion of Regions
- [x] Allow addition of Regions
- [ ] Allow copy and pasting of Regions
- [x] Allow translation and scale of Regions
- [ ] Allow `add [as <template>]` on Regions
- [x] Allow `add [as <location>]` on Regions
- [ ] Allow Regions to be ADD or SUBTRACT on its Tileset

#### Tileset Setting
- [ ] Allow for multiple Tileset Sets
- [x] Allow creation of a Tileset Set in Godot Editor
- [x] Allow extra rules for a specific Tileset (like the automapping in Tiled)