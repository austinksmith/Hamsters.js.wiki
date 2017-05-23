The library supports two modes of debugging each provide useful information which may assist in fine tuning performance & uncovering issues with your logic.

You can invoke debug mode by setting hamsters.debug to true or 'verbose'. Verbose mode provides quite a large amount of console spam and should not be used unless you have a deep understanding of how the library runtime functions. Normal debug mode is useful for performance profiling, verbose mode however will introduce it's own slight performance drawbacks. You can enable debug mode by either setting `hamsters.debug` to `true` or `'verbose'` like below. 

**<= 4.0.0**
```js
hamsters.debug = 'verbose';
```
**>= 4.1.0**
```js
hamsters.init({
  debug: 'verbose'
});
```