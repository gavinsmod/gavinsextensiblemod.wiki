## Xray

### Description

Xray allows the player to see through blocks, allowing only the blocks they want to
be visible.

### Known Issues

- Plants, Water, and Lava are visible.

### Settings

- __Xray Culling__: Enabling this will not reload all blocks in game, causing a limited amount of blocks to be visible, regardless if they are in the Xray list. Disabling this will cause the renderer to reload, causing all blocks within the Xray list to be visible.

- __Xray Blocks__:
<img width="1440" alt="image" src="https://github.com/user-attachments/assets/a3e76d9b-3598-4b15-9ef6-803949da3fa9" />

A grid like selection menu allowing the user to select what blocks are to be seen when X-Ray is enabled. Clicking on a block will add it or remove it depending on its current state. Clicking "Enabled Only" will cause the UI to show blocks that the user has added. Clicking "Reset" will reset the filter to defaults.

### Chat Command

`.xray`