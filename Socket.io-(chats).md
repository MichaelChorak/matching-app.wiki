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

`<!DOCTYPE html>
<html>
  <head>
    <title>Socket.IO chat</title>
    <style>
      body { margin: 0; padding-bottom: 3rem; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }

      #form { background: rgba(0, 0, 0, 0.15); padding: 0.25rem; position: fixed; bottom: 0; left: 0; right: 0; display: flex; height: 3rem; box-sizing: border-box; backdrop-filter: blur(10px); }
      #input { border: none; padding: 0 1rem; flex-grow: 1; border-radius: 2rem; margin: 0.25rem; }
      #input:focus { outline: none; }
      #form > button { background: #333; border: none; padding: 0 1rem; margin: 0.25rem; border-radius: 3px; outline: none; color: #fff; }

      #messages { list-style-type: none; margin: 0; padding: 0; }
      #messages > li { padding: 0.5rem 1rem; }
      #messages > li:nth-child(odd) { background: #efefef; }
    </style>
  </head>
  <body>
    <ul id="messages"></ul>
    <form id="form" action="">
      <input id="input" autocomplete="off" /><button>Send</button>
    </form>
  </body>
</html>`