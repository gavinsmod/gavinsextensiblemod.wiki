## Item Tracer

### Description

Item Tracer will draw a line from the center of the players screen to items that are collectable.

### Known Issues

- If a user modifies their filter string by manually editing the `settings.json` file and creates an invalid regex expression, the game will crash when Item Tracer is enabled. This is expected behavior.

### Settings
#### Item Tracer

<img width="1437" alt="image" src="https://github.com/user-attachments/assets/17342f1f-a2a1-4ee5-97de-bb5141626701" />

- __Color__: The color that the Tracer is drawn with.
- __Use Custom Filtering__: Whether to use user-defined filtering for detecting items.
- __Add Filter__: Adds a new user-defined filter.
- __Filters__: A list of user-defined filters. Clicking on the dropdown will expand it, and clicking on the filter itself will open up the configuration page for that filter.

#### Filter Configuration

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/6c7337ce-9dae-49a7-befc-b59974299828" />

- __Name__: A purely cosmetic name that allows the user to label this filter.
- __Filter__: A string literal or a regex pattern to detect items.
- __Enabled__: Whether this filter is enabled.
- __Search Lore__: Whether items lores are searched.
- __Search Name__: Whether items custom names are searched.
- __Save__: Save the current filter configuration.
- __Cancel__: Abandon changes, and go back to the Item Tracer configuration page.
- __Delete__: Deletes the current filter.

Filters are identified by a UUID located on the bottom left of the screen.

Upon entering an invalid string or regex, the mod will nag the user that their input is invalid, and forcibly disable the filter.

### Chat Command

`.itemtracer`