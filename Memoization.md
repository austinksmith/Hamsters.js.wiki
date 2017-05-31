Memoization introduced in versions [2.2](https://github.com/austinksmith/Hamsters.js/releases/tag/2.2) is an optional operating mode for the library as well as an optional parameter for individual functions. In the event that you know you will be performing the same calculation over and over, then making use of memoization can dramatically reduce the cpu cycles your application consumes as after the first computation future requests for the same function with matching input will return the result from cache. 

The implementation on this has changed several times, in general between versions [2.2](https://github.com/austinksmith/Hamsters.js/releases/tag/2.2) and [3.9.7](https://github.com/austinksmith/Hamsters.js/releases/tag/v3.9.7) made use of sessionStorage and were limited to roughly 5MB of cache depending on the browser used. In versions [3.9.8](https://github.com/austinksmith/Hamsters.js/releases/tag/v3.9.8) and later this is implemented as an in memory cache and is only limited by how much memory can be allocated to the library. 
 

In order to enable memoization mode you should set `hamsters.cache` to true, like below.

**<= 4.0.0**

```diff
+ hamsters.cache = true;
```

**>= 4.1.0**
```diff
- hamsters.cache = true;
+ hamsters.init({
+  cache: true
+ });
```

In order to enable caching for individual functions you must have the optional caching parameter set to true.

```js
function() {
  var params = {
    array:[0,1,2,3,4,5,6,7,8,9]
  };
  var args = {
    threads: 2,
    aggregate: true,
    dataType: 'Int32',
    memoize: true
  };
  hamsters.run(params, function() {
    var arr = params.array;
    arr.forEach(function(item, index) {
      rtn.data[index] = ((item * 120) / 10);
    });
  }, function(output) {
    invokeFunction(output);
  }, args.threads, args.aggregate, args.dataType, args.memoize);
}
```