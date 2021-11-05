Vandaag ben ik begonnnen met uitzoeken hoe ik data uit het json bestand kon halen, dit bleek heel simpel te zijn. Met het volgende regeltje code importeer ik de data uit de dataset:

```
import data from "./data.json";
```

Stein, uit mijn groepje, had handmatig de vragen aangepast naar korte benamingen. Bijvoorbeeld van "Wat is je favoriete soort huisdier" naar "favourite-pet", zo zou het veel gemakkelijker zijn om met de dataset te werken zei hij. Om die reden importeer ik dus zijn dataset in plaats van de dataset die we hadden gekregen.

Eenmaal geimporteerd kon ik beginnen met coderen. Dit begon erg stroef aangezien ik al een hele tijd niks meer met code had gedaan. Na wat  proberen, opzoeken op internet en waar nodig vragen stellen aan jongens in mijn groepje had ik mijn eerste stukje code. 

```
let huisdierdata = []

for (let i = 0; i < data.length; i++) {
  huisdierData.push(data[i]["favourite-pet"]);
}

Console.log(huisdierData);
```

Deze for-loop loopt door alle arrays met data in data.json en slaat alle data die bij "favourite-pet" hoort op in de array huisdierData. De data is alleen niet 'schoon', er zitten inconsistenties in zoals hieronder te zien is:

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

Deze inconsistenties ga ik morgen aanpakken.

## Recap

### Wat heb ik gedaan?
- Ik heb data geimporteerd uit de json file.
- Ik heb een for-loop gemaakt die door de data heen loopt en specifieke data opslaat in een array.

### Planning voor morgen
- Ik wil beginnen met de data opschonen
