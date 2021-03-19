### Socket.io

With socket.io you can create a real-time chatroom. Socket.IO enables real-time, bidirectional and event-based communication.
It works on every platform, browser or device, focusing equally on reliability and speed.

### How to install

For new users, Socket.io has a really good getting started guide starting at the basics with node.js. 
You can find this getting started guide by clicking [here](https://socket.io/get-started/chat).

### Integrating Socket.IO

Socket.IO is composed of two parts:

- A server that integrates with (or mounts on) the Node.JS HTTP Server socket.io
- A client library that loads on the browser side socket.io-client

During development, socket.io serves the client automatically for us, as we’ll see, so for now we only have to install one module:

`npm install socket.io
`

That will install the module and add the dependency to package.json. Now let’s edit index.js to add it:

`const app = require('express')();`

`const http = require('http').Server(app);`

`const io = require('socket.io')(http);`

`app.get('/', (req, res) => {`

  `res.sendFile(__dirname + '/index.html');`

`});`

`io.on('connection', (socket) => {`

  `console.log('a user connected');`

`});`

`http.listen(3000, () => {`

 ` console.log('listening on *:3000');`

`});`

And we have to put some JS code within the js file:  (don't forget to link the js file!)

`var socket = io();`

For now we are only in the console.log and we see when the user gets connected.

![Example in browser visualized](https://socket.io/images/chat-4.png) 

Each socket also fires a special disconnect event:

`io.on('connection', (socket) => {
  console.log('a user connected');
  socket.on('disconnect', () => {
    console.log('user disconnected');
  });
});`

Then if you refresh a tab several times you can see it in action.

![Example in browser visualized](https://socket.io/images/chat-5.png)

