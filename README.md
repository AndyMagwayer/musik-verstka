# musik-verstka

Browser prototype. Source: [index.html](index.html), [styles/main.css](styles/main.css).

## Check the hero artwork path relative to the stylesheet

The hero background in [styles/main.css](styles/main.css) resolves from the stylesheet directory, not from `index.html`. Preserve the exact asset filename when relocating the page: the present reference ends in `mainbg.svg.svg`. If the foreground is visible but the artwork is not, inspect the resolved image request first.
