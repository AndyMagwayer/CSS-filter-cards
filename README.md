# CSS-filter-cards

Open [index.html](index.html) to inspect the browser exercise.

## Check the grid gap as a separate hover state

The rule `.card-grid:hover > .card:not(:hover)` in [main.css](main.css) filters every non-hovered card when the grid itself is hovered. Move the pointer between cards into the 24px gap: the grid can remain hovered while no individual card is hovered, so every background is eligible for dimming and blur. If a future layout should dim siblings only while a card is actually targeted, use a selector/state that requires an active card and test both the gap and outside the grid.
