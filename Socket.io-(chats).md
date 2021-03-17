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

And if you point your browser to http://localhost:3000:

![Example in browser](https://socket.io/images/chat-2.png)

### Serving HTML

So far in index.js we’re calling res.send and passing it a string of HTML. Our code would look very confusing if we just placed our entire application’s HTML there, so instead we’re going to create a index.html file and serve that instead.

Let’s refactor our route handler to use sendFile instead.
On the index.js you will have to put in the following code: 

`app.get('/', (req, res) => {
  res.sendFile(__dirname + '/index.html');
});`

Next up is to put in some HTML for the display off the chat and some CSS.

HTML: 
within the body tags:
`<ul id="messages"></ul>`
    `<form id="form" action="">`
      `<input id="input" autocomplete="off" /><button>Send</button>`
    `</form>`

And the following CSS:

` body { margin: 0; padding-bottom: 3rem; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }`

      `#form { background: rgba(0, 0, 0, 0.15); padding: 0.25rem; position: fixed; bottom: 0; left: 0; right: 0; display: flex; height: 3rem; box-sizing: border-box; backdrop-filter: blur(10px); }
      #input { border: none; padding: 0 1rem; flex-grow: 1; border-radius: 2rem; margin: 0.25rem; }
      #input:focus { outline: none; }
      #form > button { background: #333; border: none; padding: 0 1rem; margin: 0.25rem; border-radius: 3px; outline: none; color: #fff; }

      #messages { list-style-type: none; margin: 0; padding: 0; }
      #messages > li { padding: 0.5rem 1rem; }
      #messages > li:nth-child(odd) { background: #efefef; }`

If you have installed nodemon and you have saved the changes the localhost on port 3000 will automatically change. If you have not installed nodemon restart the server by pressing Control + c and run `node index.js` again. When you refresh the page you will see:

![Example of the chat in browser](https://socket.io/images/chat-3.png)

For now we only have the HTML, CSS and some serverside code, but we haven't yet installed socket.io.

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