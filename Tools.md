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

//Perform this function on every element
var op = function(i) {
  return arguments[0] * 2;
};
var options = {
 operator: op,
 array: [1,2,3,4,5,6,7,8,9,10]
};
hamsters.tools.loop(options, function(output) {
 //do something with output
});
```
The loop abstraction takes the following parameters as options.

| Option        | Description   | Required  | Default |
| ------------- |:-------------:| -----:| -----: |
| operator      | Operation to perform on every element | true | |
| array         | Input data array      |   true | |
| startIndex    | Starting loop index      |    false | 0 |
| limit         | Loop limit           | false  | Input array length |
| dataType      | TypedArray dataType | false | null |
| incrementBy   | Increment n times per loop      |   false | 1 |
| threads       | Threads to split work across      |    false | 1 |