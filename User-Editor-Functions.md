### Entity Manipulation
If an entity can be translated or scaled, there will be handles that the user can click and drag to manipulate the entity. Region entities, for the most part, allow translation and scale, while spawners only allow for translation.

Some entities are forcibly locked to the grid for translation and scale, like Regions, while others are only optionally locked to the grid, like Spawners).

### Keyboard Shortcuts
- [x] **Enter:** Brings up the terminal
- [x] **Esc:** Hides the terminal
- [x] **T:** Allows the user to test the level
- [ ] **Y:** Copies the entire selection
- [ ] **P:** Pastes the entire selection on the cursor
- [ ] **R:** Runs the last command from the editor
- [ ] **Command + D:** Deletes the selected entity 

### Terminal Commands
- [ ] **add**
  - [ ] `as <template>`
  - [ ] `at <cursor | selected | default>` (missing selected)
  - [x] Automatically select the added entity only
```
add <entity> [as <template>] [at <cursor | selected | default>]

ex:
add region as grass at cursor
add spawner at selected as spider
```

- [ ] **set**
  - [x] `<entity> <property> <value>`
  - [ ] `as <template>`
```
set [<entity> <property> <value> | as <template>]

ex:
set region collision grass
set spawner char spider
set region as grass
```
