# Labels 🏷️ 
Op dag 03 kwam ik erachter dat ik niet alleen maar inputs kon gebruiken 
om de zijden van mijn cube te kunnen maken. Ik wist dat ik labels moest gebruiken
om de inputs te checken. De code voor een cube zag er in mijn html nu zo uit: 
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

## Cube 🧊 
Uit de tutorial die ik op dag 03 volgde had ik geleerd dat je zo een cube maakt:
```CSS 
  .cube label.top {
     transform: rotateX(90deg);
     margin-top: -50px;
  }

  .cube label.right {
     transform: rotateY(90deg); 
     margin-left: 50px;
  }

  .cube label.bottom {
    transform: rotateX(90deg);
    margin-top: 50px;
  }

  .cube label.left {
     transform: rotateY(-90deg);
     margin-left: -50px;
  }

  .cube label.front {
     transform: translateZ(50px); 
  }

  .cube label.back {
     transform: translateZ(-50px); 
  }
```

Ik positioneerde de cubes op deze manier: 

```CSS
.cube3 {
     transform: rotateX(-20deg) rotateY(-45deg) translateZ(200px);
}
```
Met translateX en translateZ kan ik de cubes positioneren in hun eigen row. 

Toen ik dit voor een hele row had gedaan besloot ik er nog een rij bovenop te zetten. 
De hele verplaatst ik op y-as op deze manier:
```CSS
.top-row {
     transform: translateY(-188px);
}
```

## ```pointer-events: none;```
Deze ```.top-row``` zorgde er alleen wel voor dat ik de onderste rij niet meer aan kon klikken.
Robert gaf me de tip om ```pointer-events: none;``` te gebruiken voor de ```.top-row```. En deze vervolgens uit te
zetten als de ```.bottom-row``` gecheckt is. Dit werkt alleen niet helemaal lekker. Omdat je de cubes juist
```pointer-events: none;``` wilt meegeven als het blokje daaronder niet gecheckt is. In de vakantie zou ik verder
aan werken.
