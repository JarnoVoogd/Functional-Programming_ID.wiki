Vandaag is de laatste dag dat ik kan werken aan de opdracht, ik wil graag de data optellen. In andere woorden, ik wil kunnen zien hoevaak elke oogkleur voorkomt.

code:
```
personenData.forEach((i) => {
    somPerSoort[i] = (somPerSoort[i] || 0) + 1;
  });
```
output:
```
blue: 19,           yellow: 11,
  red: 5,             brown: 20,
  'blue-gray': 1,     black: 9,
  orange: 8,          hazel: 2,
  pink: 1,            unknown: 2,
  'red, blue': 1,     gold: 1,
  'green, yellow': 1, white: 1
```
Met dit stukje code kan ik de data in 'personenData' optellen en de resultaten opslaan in 'somPerSoort'. 

Als ik dit stukje code integreer in mijn bestaande code ziet het er zo uit.

code:
```
Promise.all(allFetches).then(allePersonen => {

  for (let i = 0; i < allePersonen.length; i++) {
    personenData.push(allePersonen[i]["eye_color"]);
  }
  console.log(personenData);

  personenData.forEach((i) => {
    somPerSoort[i] = (somPerSoort[i] || 0) + 1;
  });

  console.log(somPerSoort);
});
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
[
  blue: 19,           yellow: 11,
  red: 5,             brown: 20,
  'blue-gray': 1,     black: 9,
  orange: 8,          hazel: 2,
  pink: 1,            unknown: 2,
  'red, blue': 1,     gold: 1,
  'green, yellow': 1, white: 1
]
```
Hier ga ik het bij houden voor dit vak.
## Recap

### Wat heb ik gedaan?
- Ik heb de oogkleuren van alle Star Wars characters opgehaald en opgeteld.

### Planning voor morgen
- Oplevering halen