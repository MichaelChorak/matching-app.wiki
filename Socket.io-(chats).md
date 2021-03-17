### Socket.io

With socket.io you can create a real-time chatroom. Socket.IO enables real-time, bidirectional and event-based communication.
It works on every platform, browser or device, focusing equally on reliability and speed.

### How to install

For new users, Socket.io has a really good getting started guide starting at the basics. 
At first you will need to install express: 

`npm install express`

Once it’s installed you can create an index.js file that will set up our application with the following code:

`const app = require('express')();`
`const http = require('http').createServer(app);`

`app.get('/', (req, res) => {`
`res.send('Hello world');`
`});`

`http.listen(3000, () => {`
`console.log('listening on *:3000');`
`});`

This means that it:

- Express initializes app to be a function handler that you can supply to an HTTP server (as seen in line 2).
- We define a route handler / that gets called when we hit our website home.
- We make the http server listen on port 3000.

If you run node index.js you should see the following:

![example in terminal](https://socket.io/images/chat-1.png)

