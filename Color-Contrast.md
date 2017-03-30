The difference between colors, commonly called the "contrast ratio", is an accessibility concern. While this check does not take into consideration the calculated background or foreground color, it will compare both values when specified in the same style rule. A description of the origin of the maths used in the calculation used can be found at http://juicystudio.com/article/luminositycontrastratioalgorithm.php.

## Rule Details

Rule ID: `color-contrast`

This rule is aimed at keeping your website accessible by warning whenever the color brightness and/or the color difference fall below the threshold.

The following patterns will trigger warnings

```css
.too-light {
    background-color: rgb(255, 255, 255);
    color: rgb(200, 200, 200);
}
.also-too-light {
    background: #fff url("metal.gif") no-repeat fixed center;
    color: #c8c8c8;
}
```

The following patterns will not trigger a warning
```css
.highlight {
    background-color: #fffff;
    color: #585858;
}
.active {
    background: #000000 url("metal.gif") no-repeat fixed center;
    color: #a7a7a7;
}
```
