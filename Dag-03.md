# Het einde van de vuurwerkshow 🎆 
Op dag 03 had ik een klein gebrek aan motivatie. Dit kwam vooral doordat
ik mijn project niet heel leuk vond om te maken. Het was wel grappig, maar de 
echte passie om er iets gaafs van te maken miste. 
Ik bleef de hele ochtend een beetje met dit gevoel rondhangen.
Totdat ik besloot iets totaal anders te gaan maken...

## Een frisse start
Ik ben de laatste weken bezig met 3d op het web. Voornamelijk met THREE.js
En na het volgen van een thema-sessie van Vasilis over interactie en de :has()-selector, 
besloot ik interactie en 3d te combineren. Ik wilde een soort blokkenwereld maken met alleen 
HTML en CSS. 

### Het plan 🗺️ 
Mijn plan was om een laag 3d cubes te maken waarbij je de cubes in eerste instantie niet ziet. 
Op het moment dat je over de cubes hovert wilde ik wel iets laten gebeuren, zodat de gebruiker 
ziet waar hij of zij het blok neerzet. Als de gebruiker klikt moet de cube in kwestie zichtbaar worden. 

### Bouwen maar ⚒️ 
Ik wist nog helemaal niets over 3d in CSS dus volgde ik [een tutorial van CSStricks.](https://css-tricks.com/simplifying-css-cubes-custom-properties/). Ik volgde de tutorial tot ik een beetje begreep hoe ik een cube kon maken. 
In mijn HTML wilde ik dit eerst zo doen: 

```HTML
<div class="cube cube1">
      <input type="checkbox" class="top"></input>
      <input type="checkbox" class="right"></input>
      <input type="checkbox" class="bottom"></input>
      <input type="checkbox" class="left"></input>
      <input type="checkbox" class="back"></input>
      <input type="checkbox" class="front"></input>
</div>
```
Hierin zijn de inputs de verschillende zijden van een cube. Dit zorgde echter voor een probleempje. 
Mijn cubes kwamen er hierdoor zo uit: 
https://user-images.githubusercontent.com/56347630/156776067-2198ff88-b908-4e24-8a3c-a9f711d8392f.mov

In de interactie-thema-sessie liet Vasilis zien dat je ook labels kan gebruiken om een checkbox te checken
dit moet ik gaan gebruiken. 



