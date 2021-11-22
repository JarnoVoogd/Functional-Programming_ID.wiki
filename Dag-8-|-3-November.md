Vandaag ben ik begonnen met het specifiek ophalen van 'oogkleur' data. Ik heb een stukje code geschreven dat specifiek de oogkleuren ophaalt en opslaat in een nieuw array. Op advies van Robert Spier heb ik dit in een promise gezet.

code:
```
Promise.all(allFetches).then(allePersonen => {

  for (let i = 0; i < allePersonen.length; i++) {
    personenData.push(allePersonen[i]["eye_color"]);
  }
  console.log(personenData);
```
output:
```
[
  'blue',   'yellow',        'red',     'yellow',
  'brown',  'blue',          'blue',    'red',
  'brown',  'blue-gray',     'blue',    'blue',
  'blue',   'brown',         'black',   'orange',
  'hazel',  'blue',          'brown',   'yellow',
  'brown',  'red',           'red',     'brown',
  'blue',   'orange',        'blue',    'brown',
  'brown',  'black',         'blue',    'red',
  'blue',   'brown',         'orange',  'orange',
  'orange', 'blue',          'yellow',  'orange',
  'brown',  'brown',         'yellow',  'pink',
  'hazel',  'unknown',       'yellow',  'black',
  'orange', 'brown',         'yellow',  'black',
  'brown',  'blue',          'orange',  'yellow',
  'black',  'blue',          'brown',   'brown',
  'blue',   'yellow',        'blue',    'blue',
  'brown',  'brown',         'brown',   'brown',
  'yellow', 'yellow',        'black',   'black',
  'blue',   'red, blue',     'unknown', 'gold',
  'black',  'green, yellow', 'blue',    'brown',
  'white',  'black'
]
```
Ik moest werken vandaag dus ik heb verder niet veel kunnen doen. Morgen ga ik verder met de data en een begin maken met het schrijven van documentatie.


## Recap

### Wat heb ik gedaan?
- Ik heb specifiek de oogkleur data uit de API gehaald.

### Planning voor morgen
- De data optellen.
- Mijn documentatie afmaken.