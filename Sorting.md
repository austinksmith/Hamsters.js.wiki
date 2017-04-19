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
  hamsters.run(params, function() {
      var arr = params.array;
      arr.forEach(function(item) {
        rtn.data.push((item * 120)/10);
      });
  }, function(output) {
     return output;
  }, 2, true, 'Int32', true, 'ascAlpha');
}

```