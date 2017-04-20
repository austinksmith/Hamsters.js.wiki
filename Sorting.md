Sorting introducted in version 2.7 is an optional parameter which allows for automatic sorting of your data contained within the`rtn.data` array.

 1. Numerical Sorting
    * `asc`
    * `desc`
 2. Alphabetical Sorting
    * `ascAlpha`
    * `descAlpha`

```js
function() {
  var params = {'array':[0,1,2,3,4,5,6,7,8,9]};
  var threads = 2;
  var aggregate = true;
  var dataType = 'Int32';
  var cache = true;
  hamsters.run(params, function() {
      var arr = params.array;
      arr.forEach(function(item) {
        rtn.data.push((item * 120)/10);
      });
  }, function(output) {
     return output;
  }, threads, aggregate, dataType, cache, 'ascAlpha');
}

```