# CSS-filter-cards

Open [index.html](index.html) to inspect this browser exercise.

## Avoid a persistent dimmed grid on touchscreens

The grid-hover rule in [main.css](main.css) can dim other cards whenever a browser matches `:hover`; the CSS does not check the device's hover capability. On touchscreens, a tap may emulate or retain hover even after navigation back. In a reusable grid, put the decorative scale and sibling blur inside an appropriate `@media (hover: hover)` query and confirm that tapping a card still activates its real link without requiring a first tap solely to reveal it.
