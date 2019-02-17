# Socket.io with React and Express
Socket.io can be used with a react app by connecting to the server that has socket.io running/listening. We do this by using socket.io-client package. Once we have socket.io on the server up and running with a room to subscribe to we can connect as a client like this:
```javascript
import openSocket from 'socket.io-client';
const  socket = openSocket('http://localhost:8000');
function subscribeToTimer(cb) {
  socket.on('timer', timestamp => cb(null, timestamp));
  socket.emit('subscribeToTimer', 1000);
}
export { subscribeToTimer };
```
We have now "subscribed" to the Timer event.

### Using the events from a React Component

You can now create a file called api.js on the client side that will export a function you can call to subscribe with. You will then use this function from your React Component.

```javascript
import { subscribeToTimer } from './api';
```

Now build your component class and inside the constructor you can call your function.


#### Summary
This model can be used with any sort of functionality you may want to create. Once you have made the event available on your server, you can create method that you may import to any one of your Components within your React App. This can ultimately be as robust or simple as you would like.