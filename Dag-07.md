# Refactoren met SCSS
De laatste dag ben ik bezig geweest met het refactoren van 
mijn monster-selector. Ik kreeg van Sanne en Valisis de tip
om een loop in Sass te gebruiken. Ik heb Sass wel vaker gebruikt
maar nog nooit om loops te schrijven. Met mijn kennis van Javascript was dit niet 
heel moeilijk. 

Uiteindelijk schreef ik deze code: 
```CSS
@mixin gravity {
    @for $i from 1 through 25 {
        article:has(section:first-of-type):has(div:nth-of-type(#{$i})):has(#cube1-#{$i}:not(:checked)) > section:nth-of-type(2) div:nth-of-type(#{$i}),
        article:has(section:nth-of-type(2)):has(div:nth-of-type(#{$i})):has(#cube2-#{$i}:not(:checked)) > section:nth-of-type(3) div:nth-of-type(#{$i}),
        article:has(section:first-of-type):has(div:nth-of-type(#{$i})):has(#cube1-#{$i}:not(:checked)) > section:nth-of-type(3) div:nth-of-type(#{$i})
        {
            @extend %remove-block;
        }
        article:has(section:first-of-type):has(div:nth-of-type(#{$i})):has(#cube1-#{$i}:checked) > section:nth-of-type(2) div:nth-of-type(#{$i}),
        article:has(section:nth-of-type(2)):has(div:nth-of-type(#{$i})):has(#cube2-#{$i}:checked) > section:nth-of-type(3) div:nth-of-type(#{$i}),
        article:has(section:first-of-type):has(div:nth-of-type(#{$i})):has(#cube1-#{$i}:checked) > section:nth-of-type(3) div:nth-of-type(#{$i})
        {
            @extend %add-block;
        }
        article:has(section:first-of-type):has(div:nth-of-type(#{$i})):has(#cube1-#{$i}:checked) > section:nth-of-type(2) div:nth-of-type(#{$i}):hover label,
        article:has(section:nth-of-type(2)):has(div:nth-of-type(#{$i})):has(#cube2-#{$i}:checked) > section:nth-of-type(3) div:nth-of-type(#{$i}):hover label
        {
            box-shadow: inset 0px 0px 30px rgba(124, 224, 255, 0.4);
        }
    }
}

@include gravity;
```
In deze loop zeg ik dus dat ```$i``` **tot en met ** 25 moet tellen. Het is hierbij belangrijk 
dat ```$i``` bij 1 begint en bij 25 eindigt omdat ik ```$i``` ook gebruik om ```:nth-of-type()``` 
aan te geven. En dynamische ID's te gebruiken. 

## Wegwerken van de classes
Naast het refactoren van mijn monster-selector heb ik ook nog alle classes weggewerkt. Dit was niet 
perse moeilijk, alleen een beetje veel werk. Zo nu en dan gebruik ik nog wel een ID, dit moet ik gebruiken 
om de specificity goed te krijgen. 

## Reflectie
Ik heb toch weer heel veel geleerd over CSS. Ik dacht dat dit vak heel saai voor mij zou zijn. Maar toen ik 
eenmaal een leuk project had gevonden viel dat hartstikke mee. De waardevolste nieuwe kennis is voor mij de :has()-selector, 
ik hoop ook dat ik hem snel in een echte browser kan gebruiken. Daarnaast denk ik dat de loops in Sass ook heel handig kunnen zijn.
Kortom, veel geleerd, veel gedaan, leuk vak.
