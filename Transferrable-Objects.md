To obtain the best performance possible version [2.0](https://github.com/austinksmith/Hamsters.js/releases/tag/2.0) supports an optional `dataType` argument, assuming your problem array is any one of JavaScript's typed arrays you can see up to 10x the performance boost over previous releases. If you do not know what typed arrays are please take a look at this guide [Typed Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Typed_arrays)

Starting in version [4.1.0](https://github.com/austinksmith/Hamsters.js/releases/tag/v4.1.0), any and all items passed into the `hamsters.run` parameters object that contains an [ArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer) will automatically make use of [Transferable Object](https://html.spec.whatwg.org/multipage/infrastructure.html#transferable-objects) support when available regardless of the supplied `dataType` argument value. This means that supplying the optional `dataType` argument is **only** required for your input `array` and ensuring your final output matches the supplied input `array` type.

**<= 4.0.0**

Only the typed array with index of `array` will be transferred using transferable objects.
```js
hamsters.run({
  array: new Int32Array([1,2,3,4,5,6,7,8,9,10);
  int16array: new Int8Array([1,2,3,4,5,6,7,8,9,10);
})
```
**>= 4.1.0**

Both supplied typed arrays will be transferred using transferable objects, the optional `dataType` argument will ensure the library returns an output matching the typed array with index of `array`.
```js
hamsters.run({
  array: new Int32Array([1,2,3,4,5,6,7,8,9,10);
  int16array: new Int8Array([1,2,3,4,5,6,7,8,9,10);
})
```

You may write a function to make use of these like so

```js
function() {
  var params = {
    array:[0,1,2,3,4,5,6,7,8,9]
  };
  var args = {
    threads: 2,
    aggregate: true,
    dataType: 'Int32',
  };
  hamsters.run(params, function() {
    var arr = params.array;
    arr.forEach(function(item, index) {
      rtn.data[index] = ((item * 120) / 10);
    });
  }, function(output) {
    invokeFunction(output);
  }, args.threads, args.aggregate, args.dataType);
}

```
Where `dataType` is one of the below options.

* `Int8`
* `Int16`
* `Int32`
* `Uint8` 
* `Uint8Clamped` 
* `Uint16`
* `Uint32`
* `Float32` 
* `Float64`