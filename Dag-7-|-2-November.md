Vandaag ben ik verder gegaan met het (succesvol) ophalen van mijn data. Het is mij gisteren gelukt om data uit [SWAPI](https://swapi.dev/documentation#intro) te halen. Bij het ophalen deed zich wel een probleem voor, een aantal characters blijken corrupte data te bevatten, ik krijg steeds errors en mijn computer blijft proberen de data op te halen. 

Ik wilde een normale forLoop gebruiken maar dit gaat dus niet. Als ik mijn computer zijn gang laat gaan gaat hij een keer crashen, hier moest ik dus iets op verzinnen.

code:
```
let endFetch = 0;

for (let i = 0; endFetch < 5; i++) {
  await fetchPeople(i).then(persoon => {
    if (!persoon.detail) {
      allFetches.push(persoon);
    } else {
      endFetch++;
    }
  });
}
```
Ik kwam hier niet uit maar gelukkig had Daan Zwarthoed een slimme oplossing. In dit stukje code stel ik dat de for loop door moet gaan zolang zich er minder dan 5 errors voor hebben gedaan. Daarnaast gebruik ik een if-else om bij te houden hoeveel errors er zijn, is er geen error dan wordt de data naar een array ( allFetches) gepusht, is er wel een error dan wordt er +1 geteld bij endFetch (waar het aantal errors bijgehouden wordt).



## Recap

### Wat heb ik gedaan?
- Ik heb succesvol data uit de API gehaald.
- Ik heb een stukje code geschreven dat ervoor zorgt dat ik maximaal 5 errors kan ophalen, zodat mijn computer niet crashed.

### Planning voor morgen
- De data opschonen.