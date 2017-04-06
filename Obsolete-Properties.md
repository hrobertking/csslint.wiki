Several properties have become obsolete, either through regular deprecation or through not ever making it onto the web standard track. Support for these properties is minimal and the use of them, while rare, should be avoided entirely.

This rule will warn when any of the following is used: `appearance`, `azimuth`, `behavior`, `binding`, `drop-initial-after-adjust`, `drop-initial-after-align`, `drop-initial-before-adjust`, `drop-initial-before-align`, `drop-initial-size`, `drop-initial-value`, `fit`, `fit-position`, `grid-cell-stacking`, `grid-column-align`, `grid-column-sizing`, `grid-column-span`, `grid-columns`, `grid-flow`, `grid-layer`, `grid-row-align`, `grid-row-sizing`, `grid-row-span`, `grid-rows`, `hyphenate-after`, `hyphenate-before`, `hyphenate-character`, `hyphenate-lines`, `hyphenate-resource`, `ime-mode`, `marquee-direction`, `marquee-play-count`, `marquee-speed`, `marquee-style`, `move-to`, `nav-index`, `overflow-style`, `page-policy`, `punctuation-trim`, `rotation`, `rotation-point`, `ruby-overhang`, `ruby-span`, `target`, `target-name`, `target-new`, `target-position`, `text-outline`, `text-wrap`, `user-modify`, `white-space-collapse`.

## Rule Details

Rule ID: `obsolete-properties`

Any use of a property on the "obsolete" list will trigger a warning.

