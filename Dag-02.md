# Background-attachment: fixed;

Vandaag heb ik geëxperimenteerd met de feedback van Vasilis. 
Vasilis zei dat ik met ```background-attachment: fixed;``` ervoor kon zorgen 
dat ik het hoofd van Bob Ross in het verwerk kan zien. 

Hiervoor maakte ik een aantal ```<li></li>``` aan en die gaf ik de volgende 
styling mee: 

```css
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
