# The power of the :has() selector 👪 
In het voortgangsgesprek met Vasilis dat ik had op de Vrijdag voor de vakantie, 
kreeg ik de tip om toch echt eens naar :has() te kijken. Dit besloot ik in de vakantie 
te doen. Hiervoor moest ik eerst wel even de [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/) downloaden. 


## :has()-selector testen 🧪 
Daarna begon het testen van de selector. In eerste instantie vond ik de syntax
een beetje verwarrend. Maar uiteindelijk kwam ik erachter dat je ieder element kan selecteren
door de :has()-selector te chainen. Daar kwam uiteindelijk weer deze code uit: 
```CSS
.container:has(.middle-row):has(.cube1):has(input:checked) > .top-row > .cube9 label{
     pointer-events: all;
     background-color: bisque;
}
```

Het probleem met deze code was dat de labels van ```.cube9``` in de ```.top-row``` door alle 
cubes in ```.middle-row``` de ```background-color: bisque;``` krijgt. Dat is natuurlijk niet de bedoeling. 
Maar de interactie met de :has()-selector werkt wel. 

## Specificity issue 🚫 
Ik kwam erachter dat het probleem kwam door de ```:has(input:checked)```. De browser interpreteerde dit blijkbaar
als _"selecteer alle inputs in .first-row_" (first-row is in de bovenstaande code nog middle-row, ik heb de class hernoemt).
Hierdoor kwam ik uiteindelijk op deze code: 
```CSS
.container:has(.first-row):has(.cube11):has(#cube11:checked) > .second-row .cube12
```
Dit deed ik 9 keer, voor alle blokken in de rows: 
```CSS
 .container:has(.first-row):has(.cube11):has(#cube11:checked) > .second-row .cube12,
 .container:has(.first-row):has(.cube21):has(#cube21:checked) > .second-row .cube22,
 .container:has(.first-row):has(.cube31):has(#cube31:checked) > .second-row .cube32,
 .container:has(.first-row):has(.cube41):has(#cube41:checked) > .second-row .cube42,
 .container:has(.first-row):has(.cube51):has(#cube51:checked) > .second-row .cube52,
 .container:has(.first-row):has(.cube61):has(#cube61:checked) > .second-row .cube62,
 .container:has(.first-row):has(.cube71):has(#cube71:checked) > .second-row .cube72,
 .container:has(.first-row):has(.cube81):has(#cube81:checked) > .second-row .cube82,
 .container:has(.first-row):has(.cube91):has(#cube91:checked) > .second-row .cube92 {
     pointer-events: all;
 }
```
Ik moest ook vertellen wat de cubes moeten doen als de onderliggende cube niet is gecheckt: 

```CSS
 .container:has(.first-row):has(.cube11):has(#cube11:not(:checked)) > .second-row .cube12,
 .container:has(.first-row):has(.cube21):has(#cube21:not(:checked)) > .second-row .cube22,
 .container:has(.first-row):has(.cube31):has(#cube31:not(:checked)) > .second-row .cube32,
 .container:has(.first-row):has(.cube41):has(#cube41:not(:checked)) > .second-row .cube42,
 .container:has(.first-row):has(.cube51):has(#cube51:not(:checked)) > .second-row .cube52,
 .container:has(.first-row):has(.cube61):has(#cube61:not(:checked)) > .second-row .cube62,
 .container:has(.first-row):has(.cube71):has(#cube71:not(:checked)) > .second-row .cube72,
 .container:has(.first-row):has(.cube81):has(#cube81:not(:checked)) > .second-row .cube82,
 .container:has(.first-row):has(.cube91):has(#cube91:not(:checked)) > .second-row .cube92{
     pointer-events: none;
 }
```


## ```Pointer-events: none;``` wordt ```display: none;```
Na het schrijven van deze code kwam ik erachter dat ```pointer-events: none;``` niet werkt.
Omdat je dan weliswaar niet op de .second-row kan klikken maar de cubes zijn er wel. Dit 
betekent dat je er dus ook niet doorheen kan klikken om zo de cubes in .first-row te kunnen 
neerzetten. Ik moet de cubes dus echt ```display: none``` geven. En dan ```display: block als de
cubes wel aangeklikt kunnen worden. 




