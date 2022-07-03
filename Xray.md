## Xray

### Description

Xray allows the player to see through blocks, allowing only the blocks they want to
be visible.

### Known Issues

- Plants, Water, and Lava are visible.

### Settings

- Xray Culling
    - Enabling this will not reload all blocks in game, causing a limited amount of blocks to
      be visible, regardless if they are in the Xray list. Disabling this will cause the renderer to
      reload, causing all blocks within the Xray list to be visible.
- Block List
    - This is a list of blocks that will be visible. This will eventually be user-controlled,
      but at the moment it is a list of ore blocks.

### Chat Command

`.xray`