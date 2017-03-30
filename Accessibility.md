There are several known issues that affect the accessibility of a website, several of them are linked directly to the style rules used. While it is possible for a user to override the style(s) used on a website, they don't always do that, and implementing this rule will check most of the common modifications that make accessing the information on your site difficult.

## Rule Details

Rule ID: `accessibility`

This rule is aimed at keeping your website accessible by warning whenever content is
- absolutely positioned (making it potentially difficult to discover)
- hidden from assistive technology (by any of several techniques)
  * by use of the `content` property
  * by setting `display` to "none"
  * by setting `height` or `width` to zero without an associated `after` or `before` pseudoelement
  * by setting `visibility` to "hidden"
- difficult to read without overriding styles
  * by having an absolute unit associated with `font-size`, `margin`, or `padding`
  * by having insufficient contrast between background and foreground colors
- tied to a specific input device type, e.g., a mouse
  * by specifying `hover` (mouse) without also specifying `active` and `focus` (keyboard)
  * by removing the focus outline

The following patterns will trigger warnings

```css
.generally-inaccessible {
    background-color: #fff;
    color: #ffe;
    content: "You will never see this";
    display: none;
    font-size: 13px;
    height: 0;
    overflow: hidden;
    position: absolute;
    visibility: hidden;
    width: 0;
}
.device-dependent-inaccessible:focus {
    outline: none;
}
```

The following rules and declarations will not trigger a warning
```css
.no-size:before {
    height: 0;
    width: 0;
}
.good-contrast {
    background-color: #fff;
    color: #000;
}
.resizable-font {
    font-size: 1em;
    margin: 0.1em;
    padding: 0.2em;
}
```
