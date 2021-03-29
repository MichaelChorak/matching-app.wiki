# Fetch a public external API from the server and render that data
The Fetch API provides a JavaScript interface that provides access to manipulate parts of the HTTP Pipeline. This allows the fetch () method to make a network requests similar to XMLHttpRequest (XHR). The new API offers a powerful and flexible set of functions, with which data can be retrieved from sources / database.

**How does Fetch method work: **
In the fetch (“”) method, you provide a required argument, usually to a file name or http link where the data come from. It returns a promise with which a request is made, here it is checked whether it is successful or not. If not, the error is caught in the `.catch` and then displays the error message.

Fetch method example
```javascript
fetch('./api/some.json')
  .then(
    function(response) {
      if (response.status !== 200) {
        console.log('Looks like there was a problem. Status Code: ' +
          response.status);
        return;
      }

      // Examine the text in the response
      response.json().then(function(data) {
        console.log(data);
      });
    }
  )
  .catch(function(err) {
    console.log('Fetch Error :-S', err);
  });
```

## Cross-origin requests
To admit the data from the browser, this will based on the HTTP-header where you can provide domain, scheme or port.
- Uses XMLHttpRequest to make a request
- “Fetch (and XMLHttpRequest) follow the same-origin policy. This means that browsers restrict cross-origin HTTP requests from within scripts. (Developers.Google)”

Example Cross-origin requests:
``` JavaScript
// From http://foo.com/
fetch('http://bar.com/data.json')
.then(function(response) {
  // Do something with response
});
```
## Bronnen
Developer Mozilla (2021). Fetch API. Retrieved from, 
https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API 

Developer Mozilla (2021). Using fetch. Retrieved from,
https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch 

Developer Mozilla (2021). Cross-Origin Resource Sharing (CORS). Retrieved from,
https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS

Developers Google (2021). Introduction to Fetch. Retrieved from,
https://developers.google.com/web/updates/2015/03/introduction-to-fetch 

Developers Google (2021). Working with the Fetch API. Retrieved from,
https://developers.google.com/web/ilt/pwa/working-with-the-fetch-api 
 
