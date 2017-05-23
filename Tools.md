The library provides a few useful tools for doing everyday javascript actions in a background thread these should make threading implementations easier.

For example you can easily parse a json string in a background thread like so

```js
hamsters.tools.parseJson(string, function(json) {
 //do something with output
});
```
Additionally can easily stringify a json object in a background thread like so

```js
hamsters.tools.stringifyJson(json, function(string) {
 //do something with output
});
```
You can also generate a random array of integers on a background thread for testing.

```js
 hamsters.tools.randomArray(number, function(output) {
  //do something with output
 });
```

However the most powerful abstraction is the for loop abstraction, makes use of [Arguments](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments)

```js
var op = function(i) { //Perform this function on every element
  return arguments[0] * 2;
};
var options = {
  operator: op, //Operation to perform on every element
  array: [1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20], //Input array 
  startIndex: 0, //Optional Starting index for loop default of 0
  limit: null, //Optional Loop limit, eg. 4 to only compute elements 0-3 default of input array length
  dataType: 'Int32', //Optional dataType param default null
  incrementBy: 1, //Optional Increment amount per loop default of 1
  threads: 1 //Optional number of threads to execute across for parallel computing default of 1
};
hamsters.tools.loop(options, function(output) {
 //do something with output
});
```