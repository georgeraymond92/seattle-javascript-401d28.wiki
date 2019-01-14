# Async
### The Error First Callback
Node frequently uses callbacks to enable a balanced, non-blocking flow of asynchronous control across modules and applications. Node relies on asynchronous code to operate efficiently and quickly. Having a protocol to define how to handle all these async calls is essential. The error first callback. 
##### The error first protocol looks like this:
* The first argument of the callback is reserved for an error object. If an error occurred, it will be returned by the first err argument.
* The second argument of the callback is reserved for any successful response data. If no error occurred, err will be set to null and any successful data will be returned in the second argument.
##### Example
```javascript
fs.readFile('/foo.txt', function(err, data) {
  // If an error occurred, handle it (throw, propagate, etc)
  if(err) {
    console.log('Unknown Error');
    return;
  }
  // Otherwise, log the file contents
  console.log(data);
});
```