Vandaag is de tweede week van dit vak begonnen. In de eerste week heb ik geoefend met het opschonen van (en uberhaupt werken met) data. Nu moet ik data uit een API halen en daar iets mee doen.

De eerste stap is een api vinden waar ik wat mee kan, aangezien het aanbod gigantisch is was dit even zoeken. Uiteindelijk heb ik gekozen voor [SWAPI](https://swapi.dev/documentation#intro), een Star Wars API. 

Ik had nog nooit met een API gewerkt en wist dus ook niet hoe ik data op moest halen, gelukkig kon Stein Bergervoet mij op weg helpen.

```
function fetchPeople(id) {
  const url = `https://swapi.dev/api/people/${id}/`;
  return fetch(url)
    .then(response => response.json())
}
```

Met dit stukje code haal ik personen uit de API, de opgehaalde data wordt dan omgezet naar .json zodat ik er daadwerkelijk iets mee kan gaan doen.

Ik loop alleen wel tegen een probleem aan. Wanneer ik data op probeer te halen krijg ik na een aantal succesvole resulaten alleen maar errors. Het lijkt erop dat bepaalde "personen" corrupte data bevatten, hier wil ik morgen mee aan de slag.



## Recap

### Wat heb ik gedaan?
- Ik heb een API gekozen.
- Ik het een stukje code geschreven waarmee ik data ophaal uit de API.

### Planning voor morgen
- Het probleem met de corrupte data oplossen.
- Als ik nog tijd heb beginnen met het "opschonen" van de data.
