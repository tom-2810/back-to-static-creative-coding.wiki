# Concept

Pretty pop-art page-transition

## Inspiratie

Ik heb dit concept bij Pinterest opgezocht:

<img width="1024" alt="Screenshot 2023-12-07 at 18 04 09" src="https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/e8d4799c-e77f-466d-8e75-129e7e56b3bc">

# Ontwerpen

Ik wil op page-transition een typisch pop-art WOW wolkje tonen. Met als achtergrond van die bekende strepen die ook hierboven bij de inspiratie terug te vinden zijn.

## Schetsen

![spike-1-schets](https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/77e6a658-90bb-4494-9941-bed8c3284b6a)

## Assets

![wow-pop-art-lettering-poster-free-png 1](https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/21b56423-79f4-4de0-9090-4794da93c533)

# Bouwen

Voor mijn portfolio wil ik ook een page-transition gaan toepassen. Dit wil ik het liefst met GSAP doen, zodat de animaties alleen met JS werken. Ook heb ik gemerkt dat Svelte transitions niet zo goed samen met GSAP werkt. Dit komt omdat GSAP ScrollTrigger de elementen posities zoekt, zodra alle elementen gerenderd zijn (onMount). Maar Svelte kan dan nog de elementen aan het verplaatsen zijn, waardoor GSAP in de war raakt.
Helaas merk ik tijdens het bouwen, dat de pagina's een volledige reload doen doordat ik `window.location = destination;` gebruik. Hiermee kan ik direct na de GSAP animatie de gebruiker daadwerkelijk laten navigeren. Voor mijn portfolio wil ik nog andere opties onderzoeken, want door deze reload wordt de client-side rendering niet ingezet door de browser...

De achtergrond heb ik gemaakt met een gradient.
```css
background: repeating-conic-gradient(hotpink 0 10deg, rgb(98, 255, 0) 0 20deg);
```

Ook wilde ik een geluidje toevoegen wanneer de "WOW" tevoorschijn komt. Dit heb ik gemaakt door gebruik te maken van het Audio Object.

```js
import wowSound from '$lib/assets/wow.mp3'
import { onMount } from "svelte";

onMount(() => {
  let wow = new Audio();
  wow.src = wowSound
});
```

De Page-transition werkt niet zonder JS. De gebruiker kan gewoon navigeren en met JS word dit enhancend met een page-transition animatie.

https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/a356f823-d8f6-477d-bfb2-3bf45a262526

# Testen

## User Test