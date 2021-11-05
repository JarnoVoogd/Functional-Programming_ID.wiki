Vandaag wil ik optellen hoeveel huisdieren er zijn per soort. Voor dit soort dingen is het erg belangrijk dat de data opgeschoond is, als ik mijn data niet goed opgeschoond had gisteren was het tellen niet mogelijk geweest.

Om op te tellen hoeveel huisdieren er per soort zijn heb ik eerst een lege array aangemaakt genaamd somPerSoort, deze array zal ik gebruiken om de getelde data heen te pushen. Ik wilde dit eerst met een for-loop doen maar Daan Zwarthoed, een medestudent, gaf mij als tip dat ik dit beter een forEach kon gebruiken. Ik had dit nog niet zo vaak gebruikt  dus hij heeft  mij hiermee geholpen.

Code:
```
huisdierData.forEach((i) => {
  somPerSoort[i] = (somPerSoort[i] || 0) + 1;
});

Console.log(somPerSoort);
```
Output:
```
  Kat: 11,    Hond: 16,
  Vis: 1,     Wasbeer: 1,
  Leguaan: 1, Dachshund: 1,
  Kip: 1,     Vogel: 1,
  Bosgems: 1
```

Nu ik gedaan had wat ik wilde doen met de huisdier data wilde ik iets doen met de favoriete-datum data.

Na een  beetje brainstormen kwam ik op het idee om de data om te zetten naar romeinse cijfers. Ik begon op dezelfde manier als bij de huisdier data, met het opslaan van de data in een lege array. Ik heb het op dezelfde manier gedaan als bij huisdierData, met een for-loop:

Code:
```
for (let i = 0; i < data.length; i++) {
  favoDatumData.push(data[i]["favourite-date"]);
}
```
Output:
```
'15-01-1999', '07-06-2002', '24-07-2000',
  '10-07-1999', '04-02-2000', '31-12-2021',
  '25-12-2020', '20-07-2019', '21-03-1995',
  '17-07-2019', '14-04-1996', '01-01-0001',
  '14-09-1998', '28-07-1998', '07-11-2000',
  '04-02-1997', '20-04-1889', '20-04-1889',
  '08-08-1999', '05-06-2020', '20-04-0420',
  '01-01-0001', '11-09-2001', '02-02-2002',
  '02-02-2002', '21-10-1965', '24-10-2021',
  '25-12-2000', '25-12-2022', '24-11-2000',
  '20-07-1999', '25-10-2021', '21-06-2022',
  '16-01-2021'
```

Om het om te zetten naar romeinse cijfers was het makkelijker om geen streepjes te hebben in de string, daarom heb ik iets geschreven waardoor de data gesplit wordt op elke "/":

Code:
```
for (let i = 0; i < data.length; i++) {
  favoDatumData.push(data[i]["favourite-date"]);
  favoDatumData[i] = favoDatumData[i].split("/");
}
```
Output:
```
  [ '15', '01', '1999' ], [ '07', '06', '2002' ],
  [ '24', '07', '2000' ], [ '10', '07', '1999' ],
  [ '04', '02', '2000' ], [ '31', '12', '2021' ],
  [ '25', '12', '2020' ], [ '20', '07', '2019' ],
  [ '21', '03', '1995' ], [ '17', '07', '2019' ],
  [ '14', '04', '1996' ], [ '01', '01', '0001' ],
  [ '14', '09', '1998' ], [ '28', '07', '1998' ],
  [ '07', '11', '2000' ], [ '04', '02', '1997' ],
  [ '20', '04', '1889' ], [ '20', '04', '1889' ],
  [ '08', '08', '1999' ], [ '05', '06', '2020' ],
  [ '20', '04', '0420' ], [ '01', '01', '0001' ],
  [ '11', '09', '2001' ], [ '02', '02', '2002' ],
  [ '02', '02', '2002' ], [ '21', '10', '1965' ],
  [ '24', '10', '2021' ], [ '25', '12', '2000' ],
  [ '25', '12', '2022' ], [ '24', '11', '2000' ],
  [ '20', '07', '1999' ], [ '25', '10', '2021' ],
  [ '21', '06', '2022' ], [ '16', '01', '2021' ]
```

Dit was het laatste wat ik heb gedaan vandaag.

## Recap

### Wat heb ik gedaan?
- Ik heb de data van het favoriete huisdier opgeteld.
- Ik heb een begin gemaakt met het opschonen van de favoriete-datum data.

### Planning voor morgen
- Ik wil verder gaan met het uitwerken van de favoriete-datum data.
