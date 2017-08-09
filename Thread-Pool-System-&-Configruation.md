# Hamsters.js Thread Pool

The library includes a fully featured thread pool system allowing extremely flexible library operation regardless of logical cores available on a system. The thread pool is a first-in first-out system meaning if there are pending tasks waiting for an available thread to use the library will immediately make use of the first thread that returns an output. There are a few configuration options that you can control either on an individual function level or on a global level.


* ***Global level maxThreads***

This optional configuration option is a global setting limiting the number of threads the library will make use of during operation, this setting is independent of the number of threads you define a specific function on. A global thread limit of `1` does not limit the number of threads a function can be invoked across so a function invoking `32` threads will still be split across `32` threads and pending work will be queued keeping the available global thread active until all `32` tasks have been completed. 

By default this configuration option defaults to either the number of logical cores on a system or `4` if the library is unable to detect the number of logical cores available. Additionally this configuration option has no limit though it should be noted that some environments namely FireFox enforce a per origin thread limit of `20` and you should probably leave this default or set it to a realistic amount as most likely your workloads are not going to require more than `4` threads.

You can set this value by simply passing the option within your library init call.

```js
hamsters.init({
  maxThreads: 16 
});
```

* ***Function level maxThreads***

Independent of the setting above you can also define the number of threads to split a given function across (assuming your input data can be broken into smaller chunks), this option again is not arbitrarily limited by the library and thread counts of up to `500` have been tested in the past though it's recommended to keep thread counts low since you are increasing overhead with every additional thread and will eventually encounter diminishing returns. 

Also if your input data cannot be split up into reasonably sized smaller chunks you will encounter errors, for example if you only have `100` integers to work with and you ask the library to split your task across `120` threads you've now made `20` threads with no data to work with since you only had the capacity for `100` threads all computing a single integer. 

You can easily change this value by simply changing the integer following your `onSuccess` callback function.

```js
//2 threads and let's aggregate thread results into a single output
function() {
  var params = {
    'array':[0,1,2,3,4,5,6,7,8,9]
  };
  hamsters.run(params, function() {
    var arr = params.array;
    arr.forEach(function(item) {
      rtn.data.push((item * 120)/10);
    });
  }, function(output) {
    //Do something with output
  }, 2, true);
}
```



