# Event Emitter Object
## Methods
### on()-> this method allows one or more functions to be attached to a named events
when this is called all of the methods that are attached to the emitter are called synchronously. If you want to break out of the synchronous execution of the functions being called you can use the setImmediate() or process.nextTick() methods
# Event Driven Programming
programming that is focused around events triggering functions. The Emitter object native to node or a similar module on npm can add listeners and "emitters" that trigger functions to run. You can add or take away listeners at anytime using built in methods. when using event emitters inline with object oriented programming we are able to have are objects just trigger events that have defined handling methods, rather that having to reach in to a method that we attach to our objects

