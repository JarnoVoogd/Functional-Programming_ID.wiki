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
[Link naar de pagina](https://stackoverflow.com/questions/9083037/convert-a-number-into-a-roman-numeral-in-javascript)

Ik wist niet hoe ik deze functie goed toe kon passen, ik had meerdere dingen geprobeerd en ik kwam er maar niet uit. Ik heb toen Daan Zwarthoed om hulp gevraagd en hij kwam  met een, achteraf gezien, hele logische oplossing:

Code:
```
favoDatumData.forEach((datum) => {
  datum[0] = convertToRoman(datum[0]);
  datum[1] = convertToRoman(datum[1]);
  datum[2] = convertToRoman(datum[2]);
});
```

## Recap

### Wat heb ik gedaan?
- Ik heb de data omgezet naar romeinse cijfers.
- Ik het aantal keer dat elk romeinse cijfer  voorkomt opgeteld.

### Planning voor morgen
Morgen  is het weekend. Na het weekend begint week 2 van Functional Programming.
