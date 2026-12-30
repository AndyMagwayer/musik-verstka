# musik-verstka


## Establish the mobile layout viewport

[index.html](index.html) contains no viewport metadata. A phone may display a scaled desktop-sized canvas, making narrow-layout testing misleading. Add a standard `width=device-width, initial-scale=1` viewport declaration when adapting the layout, then inspect the CSS viewport width before revisiting the fixed container sizing.
