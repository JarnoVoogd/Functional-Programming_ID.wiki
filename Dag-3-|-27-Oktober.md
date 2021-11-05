Vandaag ben ik verder gegaan waar ik gisteren gebleven was. Gisteren heb ik een for-loop gemaakt waarmee ik specifieke data op kan slaan in een array. Deze data is alleen niet 'schoon', zie hieronder de output van de for-loop:

Code:
```
let huisdierdata = []

for (let i = 0; i < data.length; i++) {
  huisdierData.push(data[i]["favourite-pet"]);
}

Console.log(huisdierData);
```

Output:
```
  'kat',
  'hond',
  'Hond',
  'Vis',
  'Kat',
  'Kat',
  'Hond',
  'Hond',
  'Kat',
  'Hond',
  'Kat',
  'Hond',
  'Kat',
  'Kat',
  'hond',
  'Kat',
  'Hond',
  'Wasbeer',
  'Hond',
  'kat',
  'Leguaan',
  'Dachshund',
  'Kip',
  'hond of hamster',
  'hond',
  'Hond',
  'Hond',
  'Hond',
  'Vogel',
  'Hond',
  'Kat',
  'Capricornis sumatraensis',
  'Hond',
  'Kat'
```
Vandaag heb ik deze inconsistenties aangepakt. Het betreft de volgende fouten:

- Wel of geen hoofdletter.
- 'Capricornis sumatraensis' moet aangepast worden.
- 'hond of hamster' is een ongeldig antwoord, hier moest ik ook iets op verzinnen.

Als eerste wilde ik dat alle antwoorden begonnen met een hoofdletter. Hier heb ik de volgende code voor gebruikt:

Code:
```
let huisdierdata = []

for (let i = 0; i < data.length; i++) {
  huisdierData.push(data[i]["favourite-pet"]);
  huisdierData[i] = huisdierData[i]
    .charAt(0)
    .toUpperCase
}

Console.log(huisdierData);
```
Output:
```
  'K', 'H', 'H', 'V', 'K', 'K', 'H',
  'H', 'K', 'H', 'K', 'H', 'K', 'K',
  'H', 'K', 'H', 'W', 'H', 'K', 'L',
  'D', 'K', 'H', 'H', 'H', 'H', 'H',
  'V', 'H', 'K', 'C', 'H', 'K'
```
Dit was natuurlijk niet wat ik wilde bereiken. Mijn tweede poging was om de originele string erachter te plakken, ook dit was niet echt waar ik op hoopte:

Code:
```
let huisdierdata = []

for (let i = 0; i < data.length; i++) {
  huisdierData.push(data[i]["favourite-pet"]);
  huisdierData[i] = huisdierData[i]
    .charAt(0)
    .toUpperCase + huisdierData[i]
}

Console.log(huisdierData);
```
Output:
```
  'Kkat',
  'Hhond',
  'HHond',
  'VVis',
  'KKat',
  'KKat',
  'HHond',
  'HHond',
  'KKat',
  'HHond',
  'KKat',
  'HHond',
  'KKat',
  'KKat',
  'Hhond',
  'KKat',
  'HHond',
  'WWasbeer',
  'HHond',
  'Kkat',
  'LLeguaan',
  'DDachshund',
  'KKip',
  'Hhond',
  'Hhond',
  'HHond',
  'HHond',
  'HHond',
  'VVogel',
  'HHond',
  'KKat',
  'CCapricornis sumatraensis',
  'HHond',
  'KKat'
```
Ik moest een manier vinden om de tweede letter in de nieuwe string te verwijderen, met een kleine toevoeging lukte dit:

Code:
```
let huisdierdata = []

for (let i = 0; i < data.length; i++) {
  huisdierData.push(data[i]["favourite-pet"]);
  huisdierData[i] = huisdierData[i]
    .charAt(0)
    .toUpperCase + huisdierData[i]
    .substring(1)
}

Console.log(huisdierData);
```
Output:
```
  'Kat',
  'Hond',
  'Hond',
  'Vis',
  'Kat',
  'Kat',
  'Hond',
  'Hond',
  'Kat',
  'Hond',
  'Kat',
  'Hond',
  'Kat',
  'Kat',
  'Hond',
  'Kat',
  'Hond',
  'Wasbeer',
  'Hond',
  'Kat',
  'Leguaan',
  'Dachshund',
  'Kip',
  'Hond',
  'Hond',
  'Hond',
  'Hond',
  'Hond',
  'Vogel',
  'Hond',
  'Kat',
  'Capricornis sumatraensis',
  'Hond',
  'Kat'
```
Dit was exact waar ik naar opzoek was, de volgende stap was 'Capricornis sumatraensis' oplossen. Dit heb ik uiteindelijk gedaan met een simpele .replace:

Code:
```
for (let i = 0; i < data.length; i++) {
  huisdierData.push(data[i]["favourite-pet"]);
  huisdierData[i] = huisdierData[i]
    .charAt(0)
    .toUpperCase + huisdierData[i]
    .substring(1)

  huisdierData[i] = huisdierData[i]
    .replace("Capricornis sumatraensis","Bosgems")
}

Console.log(huisdierData);
```
Output:
```
  'Kat',       'Hond',    'Hond',
  'Vis',       'Kat',     'Kat',
  'Hond',      'Hond',    'Kat',
  'Hond',      'Kat',     'Hond',
  'Kat',       'Kat',     'Hond',
  'Kat',       'Hond',    'Wasbeer',
  'Hond',      'Kat',     'Leguaan',
  'Dachshund', 'Kip',     'Hond',
  'Hond',      'Hond',    'Hond',
  'Hond',      'Vogel',   'Hond',
  'Kat',       'Bosgems', 'Hond',
  'Kat'
```

Nu dit ook gelukt was had ik nog één ding te doen, 'hond of hamster' oplossen. Hierbij heb ik wat hulp gekregen van Stein Bergervoet, uit mijn groepje.
```
function twoSpaces(string) {
  let array = string.split(" ");
  if (array.length > 2) {
    return array[0];
  }
  return string;
}
```
Dit is een functie die bij elke spatie de string split. Als je dan een dier hebt met twee woorden in de naam heb je twee strings, heb je een input als 'hond of hamster' dan heb je 3 strings. De functie checkt of het resultaat na splitten meer dan twee strings heeft, zo ja dan wordt alleen de eerste string getoond, zo niet dan wordt heel het resultaat getoond.

Code:
```
for (let i = 0; i < data.length; i++) {
  huisdierData.push(twoSpaces(data[i]["favourite-pet"]));
  huisdierData[i] =
    huisdierData[i].charAt(0).toUpperCase() + huisdierData[i].substring(1);

  huisdierData[i] = huisdierData[i].replace(
    "Capricornis sumatraensis",
    "Bosgems"
  );
}
```
Output:
```
  'Kat',       'Hond',    'Hond',
  'Vis',       'Kat',     'Kat',
  'Hond',      'Hond',    'Kat',
  'Hond',      'Kat',     'Hond',
  'Kat',       'Kat',     'Hond',
  'Kat',       'Hond',    'Wasbeer',
  'Hond',      'Kat',     'Leguaan',
  'Dachshund', 'Kip',     'Hond',
  'Hond',      'Hond',    'Hond',
  'Hond',      'Vogel',   'Hond',
  'Kat',       'Bosgems', 'Hond',
  'Kat'
```

Nu is alle favoriete huisdier data opgeschoond!

## Recap

### Wat heb ik gedaan?
- Ik heb de data van het favoriete huisdier opgeschoond.

### Planning voor morgen
- Ik wil optellen hoeveel huisdieren er zijn per soort.
- Ik wil iets doen met de favoriete datum data.
