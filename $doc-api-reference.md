# `$doc` injectable
## Methods
+ `createEl(elType: string): Element`: Alias for `document.createElement(elType)`
+ `select(...selectors: string[]): Element`: Alias for `document.querySelector(...selectors)`
+ `onReady(f: (e: Event) => void): void`: sets `window.onload` to `f`
+ `getBody(): Element`: returns `document.body`


## Properties
+ `base: Document`: `document` object