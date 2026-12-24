# CSS-filter-cards

Open [index.html](index.html) alongside its stylesheet to inspect the demo.

## Validate the card grid markup before adding tiles

In [index.html](index.html), an unmatched `</li>` follows the third `.card`, and the intended closing tag for `.card-grid` is written as `<div>`. Browser HTML recovery can make the demo appear to work, but when adding tiles inspect the actual DOM with DevTools and make sure every `.card` is a direct child of the grid. That structure matters because [main.css](main.css) uses `.card-grid:hover > .card:not(:hover)` for the sibling dimming effect.
