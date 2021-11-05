Vandaag wil ik verder met de favoriete-datum data. Ik moet de data omzetten naar romeinse cijfers en het liefste wil ik ook het aantal karakters per soort optellen, dus hoeveel keer komt de M voor en hoeveel keer komt de X voor etc.

Ik heb op internet een functie gevonden dat arabische cijfers om kan zetten naar romeinse cijfers:

Code:
```
function convertToRoman(num) {
  //create key:value pairs
  var romanLookup = { M: 1000, D: 500, C: 100, L: 50, X: 10, V: 5, I: 1 };
  var roman = [];
  var romanKeys = Object.keys(romanLookup);
  var curValue;
  var index;
  var count = 1;

  for (var numeral in romanLookup) {
    curValue = romanLookup[numeral];
    index = romanKeys.indexOf(numeral);

    while (num >= curValue) {
      if (count < 4) {
        //push up to 3 of the same numeral
        roman.push(numeral);
      } else {
        //else we had to push four, so we need to convert the numerals
        //to the next highest denomination "coloring-up in poker speak"

        //Note: We need to check previous index because it might be part of the current number.
        //Example:(9) would attempt (VIIII) so we would need to remove the V as well as the I's
        //otherwise removing just the last three III would be incorrect, because the swap
        //would give us (VIX) instead of the correct answer (IX)
        if (roman.indexOf(romanKeys[index - 1]) > -1) {
          //remove the previous numeral we worked with
          //and everything after it since we will replace them
          roman.splice(roman.indexOf(romanKeys[index - 1]));
          //push the current numeral and the one that appeared two iterations ago;
          //think (IX) where we skip (V)
          roman.push(romanKeys[index], romanKeys[index - 2]);
        } else {
          //else Example:(4) would attemt (IIII) so remove three I's and replace with a V
          //to get the correct answer of (IV)

          //remove the last 3 numerals which are all the same
          roman.splice(-3);
          //push the current numeral and the one that appeared right before it; think (IV)
          roman.push(romanKeys[index], romanKeys[index - 1]);
        }
      }
      //reduce our number by the value we already converted to a numeral
      num -= curValue;
      count++;
    }
    count = 1;
  }
  return roman.join("");
}
```
[Link naar de pagina waar ik de code vandaan heb](https://stackoverflow.com/questions/9083037/convert-a-number-into-a-roman-numeral-in-javascript)

Ik wist niet hoe ik deze functie goed toe kon passen, ik had meerdere dingen geprobeerd en ik kwam er maar niet uit. Ik heb toen Daan Zwarthoed om hulp gevraagd en hij kwam  met een, achteraf gezien, hele logische oplossing:

Code:
```
favoDatumData.forEach((datum) => {
  datum[0] = convertToRoman(datum[0]);
  datum[1] = convertToRoman(datum[1]);
  datum[2] = convertToRoman(datum[2]);
});
```

Nadat de data omgezet is naar romeinse cijfers moesten de omgezette cijfers in een nieuw array gezet worden. Ik heb dus een lege array aangemaakt genaamd correcteData. Om de data in de lege array te krijgen heb ik een for-loop gebruikt.

Code:
```
for (let i = 0; i < favoDatumData.length; i++) {
  correcteData.push(favoDatumData[i]);
}

Console.log(correcteData)
```
Output:
```
  [ 'XV', 'I', 'MCMXCIX' ],
  [ 'VII', 'VI', 'MMII' ],
  [ 'XXIV', 'VII', 'MM' ],
  [ 'X', 'VII', 'MCMXCIX' ],
  [ 'IV', 'II', 'MM' ],
  [ 'XXXI', 'XII', 'MMXXI' ],
  [ 'XXV', 'XII', 'MMXX' ],
  [ 'XX', 'VII', 'MMXIX' ],
  [ 'XXI', 'III', 'MCMXCV' ],
  [ 'XVII', 'VII', 'MMXIX' ],
  [ 'XIV', 'IV', 'MCMXCVI' ],
  [ 'I', 'I', 'I' ],
  [ 'XIV', 'IX', 'MCMXCVIII' ],
  [ 'XXVIII', 'VII', 'MCMXCVIII' ],
  [ 'VII', 'XI', 'MM' ],
  [ 'IV', 'II', 'MCMXCVII' ],
  [ 'XX', 'IV', 'MDCCCLXXXIX' ],
  [ 'XX', 'IV', 'MDCCCLXXXIX' ],
  [ 'VIII', 'VIII', 'MCMXCIX' ],
  [ 'V', 'VI', 'MMXX' ],
  [ 'XX', 'IV', 'CDXX' ],
  [ 'I', 'I', 'I' ],
  [ 'XI', 'IX', 'MMI' ],
  [ 'II', 'II', 'MMII' ],
  [ 'II', 'II', 'MMII' ],
  [ 'XXI', 'X', 'MCMLXV' ],
  [ 'XXIV', 'X', 'MMXXI' ],
  [ 'XXV', 'XII', 'MM' ],
  [ 'XXV', 'XII', 'MMXXII' ],
  [ 'XXIV', 'XI', 'MM' ],
  [ 'XX', 'VII', 'MCMXCIX' ],
  [ 'XXV', 'X', 'MMXXI' ],
  [ 'XXI', 'VI', 'MMXXII' ],
  [ 'XVI', 'I', 'MMXXI' ]
```
De data was omgezet naar romeinse cijfers maar nogsteeds gesplit. De data moest weer aan elkaar net zoals je een datum normaal zou schrijven, 07/11/2000 of 07-11-2000. Ik heb gekozen voor de weergave met streepjes. Om de drie aparte strings binnen  elk array weer aan elkaar te plakken heb ik een korte functie geschreven genaamd rejoin.

Code:
```
function rejoin(string) {
  let array = string.join("-");
  return array;
}
```
Deze functie plakt in feite  strings aan elkaar met een "-" ertussen.

De functie rejoin heb ik toegevoegd aan de push in de for-loop, zo wordt de data in een nieuwe array gezet en meteen aan elkaar geplakt met een "-" ertussen.

Code:
```
for (let i = 0; i < favoDatumData.length; i++) {
  correcteData.push(rejoin(favoDatumData[i]));
}

Console.log(correcteData)
```
Output:
```
  'XV-I-MCMXCIX',      'VII-VI-MMII',
  'XXIV-VII-MM',       'X-VII-MCMXCIX',
  'IV-II-MM',          'XXXI-XII-MMXXI',
  'XXV-XII-MMXX',      'XX-VII-MMXIX',
  'XXI-III-MCMXCV',    'XVII-VII-MMXIX',
  'XIV-IV-MCMXCVI',    'I-I-I',
  'XIV-IX-MCMXCVIII',  'XXVIII-VII-MCMXCVIII',
  'VII-XI-MM',         'IV-II-MCMXCVII',
  'XX-IV-MDCCCLXXXIX', 'XX-IV-MDCCCLXXXIX',
  'VIII-VIII-MCMXCIX', 'V-VI-MMXX',
  'XX-IV-CDXX',        'I-I-I',
  'XI-IX-MMI',         'II-II-MMII',
  'II-II-MMII',        'XXI-X-MCMLXV',
  'XXIV-X-MMXXI',      'XXV-XII-MM',
  'XXV-XII-MMXXII',    'XXIV-XI-MM',
  'XX-VII-MCMXCIX',    'XXV-X-MMXXI',
  'XXI-VI-MMXXII',     'XVI-I-MMXXI'
```
Dit was precies wat ik wilde doen, de data omzetten naar romeinse cijfers en weer mooi tonen als een datum.

Nu wil ik graag optellen hoevaak elk romeinse cijfer voorkomt, in alle data.

Om dit te kunnen doen moest ik eerst de huidige data omzetten naar één lange string. Althans, dit hoeft niet per se maar maakt het tellen wel een stuk makkelijker. Ik heb een variabale aangemaakt waarin ik zeg dat de array correcteData omgezet moet worden naar een string. Deze variabele kan ik later gebruiken bij het tellen.

Code:
```
let datumString = correcteData.toString();
```
Om daadwerkelijk te tellen heb ik een object gemaakt waarin ik per romeins cijfer definieer hoe die getelt moet worden. 

Ik zeg dat datumString uitgevoerd moet worden, dus alle data wordt omgezet naar 1 lange string. Hierna gebruik ik .replaceAll om elk karakter, dat niet het karakter is wat ik op wil tellen, te replacen met '' oftewel niks. Nadat alle karakters, behalve degene die we willen optellen, omgezet zijn naar '' kunnen we gewoon de lengte van de string gebruiken als aantal. Er is namelijk niks meer over in de string behalve de karakters die we willen tellen!

Dit is mogelijk door de '^' die ik plaats voor het gewenste karakter. Als de '^' er niet zou staan zou ik juist het gewenste karakter replacen met ''. 

Code:
```
let aantalKeer = {
  M: datumString.replaceAll(/[^M]/g, "").length,
  C: datumString.replaceAll(/[^C]/g, "").length,
  X: datumString.replaceAll(/[^X]/g, "").length,
  V: datumString.replaceAll(/[^V]/g, "").length,
  I: datumString.replaceAll(/[^I]/g, "").length,
};

Console.log("Hoevaak komt elk romeinse cijfer voor?", aantalKeer);
```
Output:
```
Hoevaak komt elk romeinse cijfer voor? { M: 60, C: 26, X: 97, V: 39, I: 114 }
```

## Recap

### Wat heb ik gedaan?
- Ik heb de data omgezet naar romeinse cijfers.
- Ik het aantal keer dat elk romeinse cijfer  voorkomt opgeteld.

### Planning voor morgen
Morgen  is het weekend. Na het weekend begint week 2 van Functional Programming.
