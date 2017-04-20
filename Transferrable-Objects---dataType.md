To obtain the best performance possible version 2.0 supports an optional `dataType` argument, assuming your problem array is any one of JavaScript's typed arrays you can see up to 10x the performance boost over previous releases. 

If you do not know what typed arrays are please take a look at this guide [Typed Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Typed_arrays)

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