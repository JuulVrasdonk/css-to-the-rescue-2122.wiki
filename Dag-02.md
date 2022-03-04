# Background-attachment: fixed;

Vandaag heb ik geëxperimenteerd met de feedback van Vasilis. 
Vasilis zei dat ik met ```background-attachment: fixed;``` ervoor kon zorgen 
dat ik het hoofd van Bob Ross in het verwerk kan zien. 

Hiervoor maakte ik een aantal ```<li></li>``` aan en die gaf ik de volgende 
styling mee: 

```CSS
ul li {
     position: absolute;
     width: 50px;
     height: 50px;
     border-radius: 50%;
     background: url('./img/bob-ross.jpeg');
     background-size: 500px;
     background-position: center;
     background-attachment: fixed;
}
```

Deze aanpak zorgde echter voor twee problemen. 
1. Als je de li elementen beweegt, beweegt de achtergrond wel mee. Ik zou dit wel op
kunnen lossen door de achtergrond evenveel naar links kunnen bewegen als naar rechts. 
Of evenveel boven als naar beneden. 
2. Voor een vuurpijl gebruik ik nu al 12 ```<li>```. Dit wil ik later eventueel nog uitbreiden.
Al deze 12 elementen geef ik een ``` background: url('./img/bob-ross.jpeg');``` mee, dit gaat uiteindelijk
sterk ten koste van de performance. Vooral als ik meerdere vuurpijlen wil maken, om meerdere legendes uit onze
recente geschiedenis te tonen. 

## Masks
Na het testen van de ```background-attachment: fixed;```-methode. Ging ik weer onderzoek doen.
Ik kwam erachter dat er naast clip-paths (die je dus niet met meerdere tegelijk kan gebruiken) ook masks 
in CSS bestaan. In tegenstelling tot clip-paths kan je masks met meerdere tegelijk gebruiken. Hier ging ik mee
experimenteren. 

```CSS
img {
     -webkit-mask: 
     url('./img/particle.svg') 10% 50% no-repeat,
     url('./img/particle.svg') 20% 50% no-repeat,
     url('./img/particle.svg') 30% 50% no-repeat,
     url('./img/particle.svg') 40% 50% no-repeat,
     url('./img/particle.svg') 50% 50% no-repeat, 
     url('./img/particle.svg') 60% 50% no-repeat, 
     url('./img/particle.svg') 70% 50% no-repeat,
     url('./img/particle.svg') 80% 50% no-repeat,
     url('./img/particle.svg') 90% 50% no-repeat,

     url('./img/particle.svg') 50% 10% no-repeat, 
     url('./img/particle.svg') 50% 20% no-repeat, 
     url('./img/particle.svg') 50% 30% no-repeat,
     url('./img/particle.svg') 50% 40% no-repeat,  
     url('./img/particle.svg') 50% 60% no-repeat, 
     url('./img/particle.svg') 50% 70% no-repeat, 
     url('./img/particle.svg') 50% 80% no-repeat, 
     url('./img/particle.svg') 50% 90% no-repeat,

     url('./img/particle.svg') 40% 10% no-repeat, 
     url('./img/particle.svg') 40% 20% no-repeat, 
     url('./img/particle.svg') 40% 30% no-repeat,
     url('./img/particle.svg') 40% 40% no-repeat,  
     url('./img/particle.svg') 40% 60% no-repeat, 
     url('./img/particle.svg') 40% 70% no-repeat, 
     url('./img/particle.svg') 40% 80% no-repeat, 
     url('./img/particle.svg') 40% 90% no-repeat,

     url('./img/particle.svg') 60% 10% no-repeat, 
     url('./img/particle.svg') 60% 20% no-repeat, 
     url('./img/particle.svg') 60% 30% no-repeat,
     url('./img/particle.svg') 60% 40% no-repeat,  
     url('./img/particle.svg') 60% 60% no-repeat, 
     url('./img/particle.svg') 60% 70% no-repeat, 
     url('./img/particle.svg') 60% 80% no-repeat, 
     url('./img/particle.svg') 60% 90% no-repeat,

     url('./img/particle.svg') 30% 20% no-repeat, 
     url('./img/particle.svg') 30% 30% no-repeat,
     url('./img/particle.svg') 30% 40% no-repeat,  
     url('./img/particle.svg') 30% 60% no-repeat, 
     url('./img/particle.svg') 30% 70% no-repeat, 
     url('./img/particle.svg') 30% 80% no-repeat, 

     url('./img/particle.svg') 70% 20% no-repeat, 
     url('./img/particle.svg') 70% 30% no-repeat,
     url('./img/particle.svg') 70% 40% no-repeat,  
     url('./img/particle.svg') 70% 60% no-repeat, 
     url('./img/particle.svg') 70% 70% no-repeat, 
     url('./img/particle.svg') 70% 80% no-repeat, 

     url('./img/particle.svg') 20% 30% no-repeat,
     url('./img/particle.svg') 20% 40% no-repeat,  
     url('./img/particle.svg') 20% 60% no-repeat, 
     url('./img/particle.svg') 20% 70% no-repeat, 

     url('./img/particle.svg') 80% 30% no-repeat,
     url('./img/particle.svg') 80% 40% no-repeat,  
     url('./img/particle.svg') 80% 60% no-repeat, 
     url('./img/particle.svg') 80% 70% no-repeat, 

     url('./img/particle.svg') 10% 40% no-repeat,  
     url('./img/particle.svg') 10% 60% no-repeat, 

     url('./img/particle.svg') 90% 40% no-repeat,  
     url('./img/particle.svg') 90% 60% no-repeat;


     width: 500px;
 }
```
Met een SVG geef ik de vorm aan van de masks. In dit geval is het gwn een zwart rondje. 
Masks werken in feiten hetzelfde in CSS als in Photoshop, zwart haalt content weg en wit
laten content zien. Daarna geef ik de position mee van de masks ten opzichte van het element
dat de mask moet masken. Als laatste zeg ik dat mask niet mag repeat, zoals dat bij background-image
ook gebeurt. 
