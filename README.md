# musik-verstka

Browser prototype. Source: [index.html](index.html), [styles/main.css](styles/main.css).

## Make section links explicit

The header’s links such as Speakers and Schedule have empty `href` values. If turning the mockup into a single-page event site, give each link a fragment matching an actual section ID and test it from both the top and lower on the page; a visual menu label does not create an anchor target.
