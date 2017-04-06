Although most features of CSS are case-insensitive, class and ID selectors *are* case sensitive, which means having a naming convention is more important than just a convenience. There are generally three naming conventions that are typically used: camelcase, in which each word after the first uses uppercase for the first letter, e.g., successMessage; snakecase, in which words are in lowercase and are separated by an underscore, e.g., success_message; and BEM (or BEM-like), in which words are in lowercase and are separated by a hyphen, e.g., login-message-success.

> NOTE: this rule requires changes to the CSSLint core and CLI that are available in my fork, specifically,
> src/cli/common.js (to add the name-pattern option) and src/core/CSSLint.js
> (to pass options through to rules).

## Rule Details

Rule ID: `selector-pattern`

This rule warns when a selector does not match the convention specified in the `name-pattern` option. Possible values for the `name-pattern` option are: `camelcase`, `snakecase`, and `bem` (default).

```
csslint --name-pattern=camelcase demo/demo.css
```
