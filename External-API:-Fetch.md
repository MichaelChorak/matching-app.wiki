# Fetch a public external API from the server and render that data
The Fetch API provides a JavaScript interface that provides access to manipulate parts of the HTTP Pipeline. This allows the fetch () method to make a network requests similar to XMLHttpRequest (XHR). The new API offers a powerful and flexible set of functions, with which data can be retrieved from sources / database.

Fetch method: 
“The fetch() method takes one mandatory argument, the path to the resource you want to fetch. It returns a Promise that resolves to the Response to that request, whether it is successful or not. You can also optionally pass in an init options object as the second argument (see Request). (Developer Mozilla, 2021)”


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
“Cross-Origin Resource Sharing (CORS) is an HTTP-header based mechanism that allows a server to indicate any other origins (domain, scheme, or port) than its own from which a browser should permit loading of resources. (Developer mozilla, 2021)”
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
 
