# musik-verstka

## Trace the missing header spacing

The `.header` rule in [styles/main.css](styles/main.css) declares `margin: 50 0 320px`; the nonzero `50` lacks a length unit, so in standards mode the shorthand is invalid. The page currently also omits a doctype, which can trigger quirks mode and change unitless length handling. Start by checking `document.compatMode` and the computed header margins. Add the standards-mode doctype and explicitly unit the intended spacing when adapting the page.
