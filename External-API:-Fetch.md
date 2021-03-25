# Fetch a public external API from the server and render that data
De Fetch API biedt een JavaScript-interface dat toegang geeft voor het manipuleren van delen van de HTTP Pipeline. Hiermee kan er met de methode `fetch()` netwerkverzoeken gedaan worden die lijken op XMLHttpRequest (XHR). De nieuwe API biedt een krachtige en flexibele set functies, waarmee er gegevens opgehaald kan worden vanuit bronnen/ database.

Fetch methode:
“De methode fetch () heeft één verplicht argument, het pad naar de bron die je wilt ophalen. Het retourneert een belofte die een oplossing biedt voor het antwoord op dat verzoek, of het nu succesvol is of niet. U kunt ook optioneel een init options -object doorgeven als het tweede argument (zie Request). (Developer Mozilla, 2021)”

Fetch methode voorbeeld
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
