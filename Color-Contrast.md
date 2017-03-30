The difference between colors, commonly called the "contrast ratio", is an accessibility concern. While this check does not take into consideration the calculated background or foreground color, it will compare both values when specified in the same style rule. A description of the origin of the maths used in the calculation used can be found at (http://juicystudio.com/article/luminositycontrastratioalgorithm.php).

## Rule Details

Rule ID: `color-contrast`

This rule is aimed at keeping your website accessible by warning whenever the color brightness and/or the color difference fall below the threshold.

The following patterns will trigger warnings

```css
.highlight {
    background-color: #ccc;
}
.active {
    background: #000 url("metal.gif") no-repeat fixed center;
}
```

The following patterns will not trigger a warning
```css
.highlight {
    background-color: #ccc;
    color: #000;
}
.active {
    background: #000 url("metal.gif") no-repeat fixed center;
    color: #fff;
}
```
