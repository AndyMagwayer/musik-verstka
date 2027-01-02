# musik-verstka

## Use standards mode for layout comparisons

[index.html](index.html) begins with an `html` element and does not declare a doctype. Browser quirks mode can change how boxes are sized, which makes the fixed-width layout harder to compare with the design. When adapting this example, check `document.compatMode` in the console; a document with `<!DOCTYPE html>` should report `CSS1Compat`. Recheck the header and hero geometry after the change.
