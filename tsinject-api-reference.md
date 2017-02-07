# `tsinject` object
## Methods
+ `resolve(f: (...) => any): (...) => any`: Resolves dependencies for `f` and returns the resolved version
+ `register(name: string, value: any): void`: Registers a new injectable
+ `preparef(f: (...) => any, ctx: any): (...) => any`: Same as calling `f.bind(ctx)`


## Properties
+ `injectables: {$doc: typeof $doc}`: For internal use only.  
  the `$doc` documentation is at: [munchkinhalfling/tsinject/wiki/$doc-api-reference](https://github.com/munchkinhalfling/tsinject/wiki/$doc-api-reference)