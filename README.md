# CSS Filter Cards

A card-grid experiment that separates a background image layer from each card's heading and category text.

**Open the demo.** Open [`index.html`](index.html) in a browser. Keep the sibling styles, scripts and assets with the page.

**What to try.** Hover over a desktop card and observe how the image treatment changes while the text stays separate.

**Project files.** [`main.css`](main.css).

## Change the grid and focus effect

[`main.css`](main.css) changes the columns at 540px and 960px. The heading stays in `.card__content`; the image is a separate `.card__background` layer. Compare just below and above both breakpoints, then hover a card on desktop to check how the other cards are filtered. Do not rely on hover for the heading text.
