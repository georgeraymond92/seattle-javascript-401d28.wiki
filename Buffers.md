## Buffers
Buffers referred to in the context of Node.js are defined as:
> mechanisms for reading or manipulating streams of binary data

The Buffer class was introduced as part of the Node.js API to make it possible to interact with octet streams in the context of things like TCP streams and file system operations. In short it is a way for node.js to deal with binary efficiently. buffer allows us to translate the stream of character codes and binary into something that is manipulatable and workable

```javascript
Buffer.from('someplace');
```