> NOTE: this rule requires changes to the CSSLint core and CLI that are available in my fork, specifically,
> src/cli/common.js (to add the max-rules option), src/core/Reporter.js (to fix a bug that
> showed evidence as undefined rather than an empty string), and src/core/CSSLint.js
> (to pass options through to rules).

Large stylesheets are difficult to maintain.

## Rule Details

Rule ID: `rules-max`

This rule warns when the count of rules reaches the limit specified in the `max-rules` option.

```
csslint --max-rules=100 demo/demo.css
```
