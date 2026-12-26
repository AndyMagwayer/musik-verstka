# musik-verstka

## Keep non-list controls outside the navigation list

The header in [index.html](index.html) places the GET TICKETS button directly inside the `ul.menu`, rather than within an `li` or outside the list. The [stylesheet](styles/main.css) treats the list as a flex row. When adapting it, group navigation links as list items and place the call to action in a separate sibling (or a list item if intentional). Check list semantics in the accessibility tree and verify the separate button still aligns.
