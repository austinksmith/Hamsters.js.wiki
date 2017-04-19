Memoization introduced in versions `v2.2` is an optional operating mode for the library as well as an optional parameter for individual functions. In the event that you know you will be performing the same calculation over and over, then making use of memoization can dramatically reduce the cpu cycles your application consumes as after the first computation future requests for the same function with matching input will return the result from cache. 

The implementation on this has changed several times, in general verions between `v2.2` and `v3.9.7` made use of sessionStorage and were limited to roughly 5MB of cache depending on the browser used. In versions `v3.9.8` and later this is implemented as an in memory cache and is only limited by how much memory can be allocated to the library. 
 

In order to enable memoization mode you should set `hamsters.cache` to true, like below.

```js
hamsters.cache = true;
```

In order to enable caching for individual functions you must have the optional caching parameter set to true.

```js
function() {
  var params = {'array':[0,1,2,3,4,5,6,7,8,9]};
  hamsters.run(params, function() {
      var arr = params.array;
      arr.forEach(function(item) {
        rtn.data.push((item * 120)/10);
      });
  }, function(output) {
     return output;
  }, 2, true, Int32, true);
}
```