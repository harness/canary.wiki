


* Always use `viewBo`x for sizing, don’t add height/width to the SVG element.

* `fill="none"` should not be present on the SVG element.

* Avoid LinearGradient and other filters as they [don’t work in Safari](https://stackoverflow.com/questions/48836885/large-blurs-in-svg-filters-not-working-in-safari).

* Remove comments, they just bloat the svg.

* Make sure `xmlns` is added and defined correctly on the SVG element.

* Run SVGs through an optimising tool like [SVGO](https://jakearchibald.github.io/svgomg/). It can significantly reduce the filesize losslessly.

* Use `currentColor` for `fill` instead of a hardcoded hex value for re-usable icons. This allows UI to change icon colors via CSS easily. Logos are exceptions where colors are fixed.

*  If the SVG is too complex (or larger than 5kb), use PNG (which is optimised through a tool like [ImageOptim](https://imageoptim.com/mac) or [TinyPNG](https://tinypng.com/))