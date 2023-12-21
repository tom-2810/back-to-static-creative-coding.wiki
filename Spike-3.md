# Concept

Synthwave color animation

https://codepen.io/Tom2810/pen/poYoJrp

## Inspiratie

<img width="1267" alt="Screenshot 2023-12-21 at 21 26 15" src="https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/03d13a93-f84f-4ca9-8906-6d93223b1f16">

# Assets

![mountains](https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/6dc08ac5-82e3-4f2f-9833-4aca24dc24d4)

# Ontwerpen


# Bouwen

<img width="1147" alt="Screenshot 2023-12-21 at 21 14 37" src="https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/864036da-0630-45a3-b242-333f22bf02d6">

De kleur van de zon heb ik gemaakt met de hsl waardes.
Eerst heb ik deze aangemaakt in de `:root` selector en vervolgens aangepast voor de `.grid-container`.

```css
:root {
  --h;
  --s;
  --l;
}

.grid-container {
  --h: 340;
  --s: 100%;
  --l: 50%;
}
```

En de grid child `.grid` inherits deze instellingen.

```css
.grid-container .grid {
  background: linear-gradient(
180deg, 
transparent 0px, hsl(var(--h), var(--s), var(--l)) 0%, hsl(var(--h), var(--s), var(--l)) 2px, transparent 0px), 
linear-gradient(
90deg, transparent 0px, hsl(var(--h), var(--s), var(--l)) 0%, hsl(var(--h), var(--s), var(--l)) 3px, transparent 0px); 
}
```

Het effect van het alsmaar doorlopende kavel heb ik gemaakt door middel van het bovenstaande gradient. De animatie werkt door telkens de achtergrond positie te verplaatsen en te resetten op hetzelfde punt van een horizontale lijn.

```css
@keyframes drive {
  from {
    background-position:0 2rem
  }
  to {
    background-position:0 10rem
  }
}
```

Deze keyframe heb ik ook gebruikt voor de ruimtes die de zon een animatie geeft. Samen met een overliggende harde gradient krijgt de zon een soort van jalousie/tv-zender effect.

```css
background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 1rem,
    black 1rem,
    black
  );
```

Voor mijn vorige spike (brutalist) heb ik geleerd hoe je 3d-achtige objecten kan maken enkel met CSS. Ditzelfde heb ik toegepast om deze spike om het veld een diepte gevoel te geven.

```css
  transform: perspective(300px) rotateX(70deg) scale(1.5);
```