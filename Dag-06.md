# MEER CUBES!!! 🧊 🧊 🧊 
Op dag 06 ben ik bezig geweest met het toevoegen van cubes en toevoegen van controls. 
Ik besloot 25 cubes per row te maken en ook nog een derde row toe te voegen. 
Het was niet heel lastig om te maken. Alleen de logica van het verdwijnen van cubes als de cube
eronder unchecked was moest ik een beetje tweaken. 


## De monster-selector 👹 
Pas op, dit wordt een lange selector: 
```CSS
 .container:has(.first-row):has(.cube11):has(#cube11:not(:checked)) > .second-row .cube12,
 .container:has(.first-row):has(.cube21):has(#cube21:not(:checked)) > .second-row .cube22,
 .container:has(.first-row):has(.cube31):has(#cube31:not(:checked)) > .second-row .cube32,
 .container:has(.first-row):has(.cube41):has(#cube41:not(:checked)) > .second-row .cube42,
 .container:has(.first-row):has(.cube51):has(#cube51:not(:checked)) > .second-row .cube52,
 .container:has(.first-row):has(.cube61):has(#cube61:not(:checked)) > .second-row .cube62,
 .container:has(.first-row):has(.cube71):has(#cube71:not(:checked)) > .second-row .cube72,
 .container:has(.first-row):has(.cube81):has(#cube81:not(:checked)) > .second-row .cube82,
 .container:has(.first-row):has(.cube91):has(#cube91:not(:checked)) > .second-row .cube92,
 .container:has(.first-row):has(.cube101):has(#cube101:not(:checked)) > .second-row .cube102,
 .container:has(.first-row):has(.cube111):has(#cube111:not(:checked)) > .second-row .cube112,
 .container:has(.first-row):has(.cube121):has(#cube121:not(:checked)) > .second-row .cube122,
 .container:has(.first-row):has(.cube131):has(#cube131:not(:checked)) > .second-row .cube132,
 .container:has(.first-row):has(.cube141):has(#cube141:not(:checked)) > .second-row .cube142,
 .container:has(.first-row):has(.cube151):has(#cube151:not(:checked)) > .second-row .cube152,
 .container:has(.first-row):has(.cube161):has(#cube161:not(:checked)) > .second-row .cube162,
 .container:has(.first-row):has(.cube171):has(#cube171:not(:checked)) > .second-row .cube172,
 .container:has(.first-row):has(.cube181):has(#cube181:not(:checked)) > .second-row .cube182,
 .container:has(.first-row):has(.cube191):has(#cube191:not(:checked)) > .second-row .cube192,
 .container:has(.first-row):has(.cube201):has(#cube201:not(:checked)) > .second-row .cube202,
 .container:has(.first-row):has(.cube211):has(#cube211:not(:checked)) > .second-row .cube212,
 .container:has(.first-row):has(.cube221):has(#cube221:not(:checked)) > .second-row .cube222,
 .container:has(.first-row):has(.cube231):has(#cube231:not(:checked)) > .second-row .cube232,
 .container:has(.first-row):has(.cube241):has(#cube241:not(:checked)) > .second-row .cube242,
 .container:has(.first-row):has(.cube251):has(#cube251:not(:checked)) > .second-row .cube252,

 .container:has(.second-row):has(.cube12):has(#cube12:not(:checked)) > .third-row .cube13,
 .container:has(.second-row):has(.cube22):has(#cube22:not(:checked)) > .third-row .cube23,
 .container:has(.second-row):has(.cube32):has(#cube32:not(:checked)) > .third-row .cube33,
 .container:has(.second-row):has(.cube42):has(#cube42:not(:checked)) > .third-row .cube43,
 .container:has(.second-row):has(.cube52):has(#cube52:not(:checked)) > .third-row .cube53,
 .container:has(.second-row):has(.cube62):has(#cube62:not(:checked)) > .third-row .cube63,
 .container:has(.second-row):has(.cube72):has(#cube72:not(:checked)) > .third-row .cube73,
 .container:has(.second-row):has(.cube82):has(#cube82:not(:checked)) > .third-row .cube83,
 .container:has(.second-row):has(.cube92):has(#cube92:not(:checked)) > .third-row .cube93,
 .container:has(.second-row):has(.cube102):has(#cube102:not(:checked)) > .third-row .cube103,
 .container:has(.second-row):has(.cube112):has(#cube112:not(:checked)) > .third-row .cube113,
 .container:has(.second-row):has(.cube122):has(#cube122:not(:checked)) > .third-row .cube123,
 .container:has(.second-row):has(.cube132):has(#cube132:not(:checked)) > .third-row .cube133,
 .container:has(.second-row):has(.cube142):has(#cube142:not(:checked)) > .third-row .cube143,
 .container:has(.second-row):has(.cube152):has(#cube152:not(:checked)) > .third-row .cube153,
 .container:has(.second-row):has(.cube162):has(#cube162:not(:checked)) > .third-row .cube163,
 .container:has(.second-row):has(.cube172):has(#cube172:not(:checked)) > .third-row .cube173,
 .container:has(.second-row):has(.cube182):has(#cube182:not(:checked)) > .third-row .cube183,
 .container:has(.second-row):has(.cube192):has(#cube192:not(:checked)) > .third-row .cube193,
 .container:has(.second-row):has(.cube202):has(#cube202:not(:checked)) > .third-row .cube203,
 .container:has(.second-row):has(.cube212):has(#cube212:not(:checked)) > .third-row .cube213,
 .container:has(.second-row):has(.cube222):has(#cube222:not(:checked)) > .third-row .cube223,
 .container:has(.second-row):has(.cube232):has(#cube232:not(:checked)) > .third-row .cube233,
 .container:has(.second-row):has(.cube242):has(#cube242:not(:checked)) > .third-row .cube243,
 .container:has(.second-row):has(.cube252):has(#cube252:not(:checked)) > .third-row .cube253,

 .container:has(.first-row):has(.cube11):has(#cube11:not(:checked)) > .third-row .cube13,
 .container:has(.first-row):has(.cube21):has(#cube21:not(:checked)) > .third-row .cube23,
 .container:has(.first-row):has(.cube31):has(#cube31:not(:checked)) > .third-row .cube33,
 .container:has(.first-row):has(.cube41):has(#cube41:not(:checked)) > .third-row .cube43,
 .container:has(.first-row):has(.cube51):has(#cube51:not(:checked)) > .third-row .cube53,
 .container:has(.first-row):has(.cube61):has(#cube61:not(:checked)) > .third-row .cube63,
 .container:has(.first-row):has(.cube71):has(#cube71:not(:checked)) > .third-row .cube73,
 .container:has(.first-row):has(.cube81):has(#cube81:not(:checked)) > .third-row .cube83,
 .container:has(.first-row):has(.cube91):has(#cube91:not(:checked)) > .third-row .cube93,
 .container:has(.first-row):has(.cube101):has(#cube101:not(:checked)) > .third-row .cube103,
 .container:has(.first-row):has(.cube111):has(#cube111:not(:checked)) > .third-row .cube113,
 .container:has(.first-row):has(.cube121):has(#cube121:not(:checked)) > .third-row .cube123,
 .container:has(.first-row):has(.cube131):has(#cube131:not(:checked)) > .third-row .cube133,
 .container:has(.first-row):has(.cube141):has(#cube141:not(:checked)) > .third-row .cube143,
 .container:has(.first-row):has(.cube151):has(#cube151:not(:checked)) > .third-row .cube153,
 .container:has(.first-row):has(.cube161):has(#cube161:not(:checked)) > .third-row .cube163,
 .container:has(.first-row):has(.cube171):has(#cube171:not(:checked)) > .third-row .cube173,
 .container:has(.first-row):has(.cube181):has(#cube181:not(:checked)) > .third-row .cube183,
 .container:has(.first-row):has(.cube191):has(#cube191:not(:checked)) > .third-row .cube193,
 .container:has(.first-row):has(.cube201):has(#cube201:not(:checked)) > .third-row .cube203,
 .container:has(.first-row):has(.cube211):has(#cube211:not(:checked)) > .third-row .cube213,
 .container:has(.first-row):has(.cube221):has(#cube221:not(:checked)) > .third-row .cube223,
 .container:has(.first-row):has(.cube231):has(#cube231:not(:checked)) > .third-row .cube233,
 .container:has(.first-row):has(.cube241):has(#cube241:not(:checked)) > .third-row .cube243,
 .container:has(.first-row):has(.cube251):has(#cube251:not(:checked)) > .third-row .cube253{
     background-color: transparent;
     display: none !important;
 }
```
Hier vertel ik dat de cubes in ```.third-row``` moeten verdwijnen als de cube in ```.second-row```
unchecked is. Dit werkte gewoon prima. Alleen bleef de cube in ```.third-row``` wel nog steeds staan als de cube
in ```.first-row``` werd unchecked. Dus voegde ik ook nog de selector toe om de blokjes in ```.third-row``` te laten 
verdwijnen als de cube in ```.first-row``` unchecked was.

## Het grid 🏁 
Om te kunnen zien waar je de blokjes kan plaatsen wilde ik een grid op de "grond" toevoegen.
Dit kon ik natuurlijk doen door een background-image mee te geven. Maar ik kon het natuurlijk 
ook zelf doen. Met een linear-gradient.

```CSS
      background-image: linear-gradient(rgb(216, 216, 216) 1px, transparent 1px), linear-gradient(90deg, rgb(216, 216, 216) 1px,    
      transparent 1px);
```

Nu moest ik alleen nog even de size bepalen en het grid centeren: 
```CSS
     background-size: 50px 50px;
     background-position: center;
```
En zo had ik een prachtig grid als vloer. 

## De controls 
Er zat nog een groot probleem in mijn interactie. Door de lagen kon ik sommige blokjes in het midden van de rows
niet meer deselecteren. Met controls wilde ik ervoor zorgen dat de gebruiker deze blokjes wel weer
zou kunnen selecteren. Ik heb lang geploeterd met display: none op de rows als je op een knop klikt in het controls 
panel. Maar dit werkt maar niet zoals ik wilde. Uiteindelijk kwam ik met een andere oplossing. Ik ging ervoor zorgen 
dat de gebruiker de rows kon verplaatsen met een klik op de knop in het layers-panel. 

Dat deed ik zo: 

```CSS
 body:has(.controls):has(#layer1:checked) > .blokkendoos > .container > .second-row{
     transform: translateX(400px) translateY(-101px);
     transition: 1s;
 }

 body:has(.controls):has(#layer1:checked) > .blokkendoos > .container > .third-row {
     transform: translateX(400px) translateY(-148px);
     transition: 1s;
 }
```
Alles werkte nu zoals ik wilde. Alleen waren de selectors bizar lang.
