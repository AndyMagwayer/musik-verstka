# musik-verstka

## Check invalid button declarations

The shared `.btn` rule in [styles/main.css](styles/main.css) uses `font-style: 16px` and `bottom: none`. Neither value is valid for its property. Check computed font size on the hero Get Started control separately from the header button, which has a later explicit `font-size: 16px`. A missing font-size declaration is not an artwork or font-loading issue.
