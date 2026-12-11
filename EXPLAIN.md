# Explanation

## Part 3 techniques

1. **Task A: Brand color:** I used token overrides in `site.css` to replace the framework's accent tokens. This rethemed links, buttons, focus rings, and accent surfaces consistently while keeping the page-specific changes out of the framework.
2. **Task B: Event grid:** I used a page-specific CSS grid in the `overrides` layer and a three-column media query. The grid is one column by default and becomes three columns at 48rem, with `minmax(0, 1fr)` preventing overflow.
3. **Task C: Newsletter widget:** I used unlayered page-specific selectors after the vendor stylesheet. This applied the Fixit font, brand colors, radius, form styles, and focus states without changing the vendor CSS.

## Cascade: newsletter widget

The widget's CSS initially won because it is unlayered. Normal declarations outside cascade layers outrank declarations in named layers, even if the layered stylesheet comes later. I placed the page-specific widget selectors outside the layer and after the vendor stylesheet, so their equal-specificity rules win by source order.

## Framework and site decisions

- **Framework fix:** I added reusable navbar, accordion, and table styles to `framework.css`. They belong in the framework because their structure and behavior could be reused by any page built with it.
- **Site fix:** I added the brand theme, event grid, sold-out card treatment, dark hero, and widget overrides to `site.css`. Those decisions are specific to Fixit and should not change every framework user.
