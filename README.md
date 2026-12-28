# musik-verstka

## Measure the menu offset before resizing the logo

The `.header` flex row in [styles/main.css](styles/main.css) adds a 90px gap, and its `.menu` adds another 830px left margin inside the 1420px-wide container. These are independent spacing mechanisms. Inspect the menu's left edge and the container's scroll width at a medium desktop size; a flexible spacer is preferable to keeping both fixed offsets if the menu should remain inside the row.
