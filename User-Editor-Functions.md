### Entity Manipulation
If an entity can be translated or scaled, there will be handles that the user can click and drag to manipulate the entity. Region entities, for the most part, allow translation and scale, while spawners only allow for translation.

Some entities are forcibly locked to the grid for translation and scale, like Regions, while others are only optionally locked to the grid, like Spawners).

### Keyboard Shortcuts
- [x] **Enter:** Brings up the terminal
- [x] **Esc:** Hides the terminal
- [ ] **T:** Allows the user to test the level
- [ ] **Y:** Copies the entire selection
- [ ] **P:** Pastes the entire selection on the cursor
- [ ] **R:** Runs the last command from the editor
- [ ] **Command + D:** Deletes the selected entity 

### Terminal Commands
- [ ] **add**
  - [ ] `as <template>`
  - [ ] `at <cursor | selected | default>` (missing selected)
```
add <entity> [as <template>] [at <cursor | selected | default>]
```

- [ ] **set**
```
set <entity> <property> <value>
```
