# Concept & Start

## Uitleg concept
Ik wil een vuurwerkshow maken waarin iconische figuren te zien in het vuurwerk. 

## Hoe ga ik dit maken? 

### Idee 01
In eerste instantie wilde ik de gezichten zichtbaar maken door clippaths te gebruiken. 
```HTML
    <main>
        <img src="./img/bob-ross.jpeg" alt="legend">
    </main>
```

Maar het probleem met idee was dat je niet meerdere clippaths op een afbeelding kan zetten.
```CSS
   clip-path: circle(3.7% at 51% 23%), circle(3.7% at 51% 18%),;
```

Vasilis adviseerde me om het effect op een andere manier voor elkaar te krijgen. 
Hij zei dat ik beter divjes en background images kon gebruiken.
