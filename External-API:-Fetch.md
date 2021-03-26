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

## Bronnen
Developer Mozilla (2021). Fetch API. Geraadpleegd van, 
https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API 

Using fetch
https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch 

https://developers.google.com/web/updates/2015/03/introduction-to-fetch 
