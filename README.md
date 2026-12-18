# CSS-filter-cards

## Keep the card width cap when reusing the grid

[main.css](main.css) sets the card grid to `width: 100%` but caps it with `max-width: var(--width-container)`. If a wide embed should use more of the available space, adjust the cap deliberately instead of increasing the responsive column count just to stretch the cards.
