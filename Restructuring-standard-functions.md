Imagine we have a sequential function that loops through several items and performs operations on them, traditionally this would be written like below.

```js
function() {
  var array = [0,1,2,3,4,5,6,7,8,9];
  var output = new Array(array.length);
  array.forEach(function(item) {
    output.push((item * 120)/10);
  });
  return output;
}

```

Now we can put this task onto its own thread like so

```diff
//1 thread and do not aggregate thread results (only one thread output)
function() {
-  var array = [0,1,2,3,4,5,6,7,8,9];
-  var output = new Array(array.length);
-  array.forEach(function(item) {
-    output.push((item * 120)/10);
-  });
-  return output;
+  var params = {
+   array:[0,1,2,3,4,5,6,7,8,9]
+  };
+  hamsters.run(params, function() {
+     var arr = params.array;
+     arr.forEach(function(item) {
+       rtn.data.push((item * 120)/10);
+     });
+  }, function(output) {
+     return output;
+  }, 1, false);
}

```

Alternatively we can split this task among 2 threads for paralell execution like so

```diff
//2 threads and let's aggregate our individual thread results into one final output
function() {
  var params = {'array':[0,1,2,3,4,5,6,7,8,9]};
  hamsters.run(params, function() {
      var arr = params.array;
      arr.forEach(function(item) {
        rtn.data.push((item * 120)/10);
      });
  }, function(output) {
     return output;
-  }, 1, false);
+  }, 2, true);
}

```
We can even define a function to split across all available threads like so

```diff
//All threads and let's aggregate our individual thread results into one final output
function() {
  var params = {'array':[0,1,2,3,4,5,6,7,8,9]};
  hamsters.run(params, function() {
      var arr = params.array;
      arr.forEach(function(item) {
        rtn.data.push((item * 120)/10);
      });
  }, function(output) {
     return output;
- }, 2, true);
+ }, hamsters.maxThreads, true);
}

```