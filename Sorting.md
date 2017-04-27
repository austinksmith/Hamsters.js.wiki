Sorting introducted in version [2.7](https://github.com/austinksmith/Hamsters.js/releases/tag/v2.7) is an optional parameter which allows for automatic sorting of your data contained within the`rtn.data` array.

 1. Numerical Sorting
    * `asc`
    * `desc`
 2. Alphabetical Sorting
    * `ascAlpha`
    * `descAlpha`

```js
function() {
  var params = {
    array:[0,1,2,3,4,5,6,7,8,9]
  };
  var args = {
    threads: 2,
    aggregate: true,
    dataType: 'Int32',
    memoize: true,
    sort: 'ascAlpha'
  };
  hamsters.run(params, function() {
    var arr = params.array;
    arr.forEach(function(item, index) {
      rtn.data[index] = ((item * 120) / 10);
    });
  }, function(output) {
    invokeFunction(output);
  }, args.threads, args.aggregate, args.dataType, args.memoize, args.sort);
}

```