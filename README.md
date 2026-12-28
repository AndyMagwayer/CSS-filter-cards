# CSS-filter-cards

Open [index.html](index.html) to inspect the browser exercise.

## Inspect the card grid after correcting markup

[index.html](index.html) contains a stray `</li>` after the third anchor and ends the `.card-grid` with an opening `<div>` instead of a closing `</div>`. Browsers can recover the tree, but the empty inserted child can participate as another grid item. Inspect direct children of `.card-grid` before adjusting row gaps; a future markup correction should ensure exactly four intended card anchors are present.
