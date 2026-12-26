# CSS-filter-cards

Open [index.html](index.html) to inspect this browser exercise.

## Check keyboard focus after removing default borders

[main.css](main.css) globally sets `border: 0` but provides no explicit `:focus-visible` styling for the linked cards. Tab through [index.html](index.html) with the pointer outside the grid; the hover-based sibling de-emphasis will not identify a keyboard-focused card. A future focus treatment should be a distinct, high-contrast outline (not merely the background scaling) and avoid obscuring the label.
