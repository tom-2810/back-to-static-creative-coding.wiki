# Concept

Electrical brutalist mosaic layout

## Inspiratie

Ik heb dit concept bij Pinterest opgezocht:

![image](https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/45367b00-69b3-4d05-ab51-b63ee1c90732)

Ook heb ik de [Melkweg](https://www.melkweg.nl/nl/) website bekeken en hoe de content wordt getoond.
De items worden met meerdere lagen geanimeerd op scroll.
Aangezien ik me met 'Mosaic layout' vooral op de plaatsing van elementen ga focussen, lijkt mij een geautomatiseerde animatie layout leuker.

<img width="1512" alt="Screenshot 2023-12-12 at 16 11 17" src="https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/0c5acc37-7cf1-4e30-878e-256c49f7818a">

Ook zie ik bij Brutalist vaak grote, statige, stoere en tikkeltje kille gebouwen. Dit wil ik vertalen naar het web met zwart-wit, grote font-size en verticale elementen.

# Ontwerpen

<img width="1350" alt="Screenshot 2023-12-12 at 16 43 07" src="https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/1dd534e7-4fc9-4e80-bbbe-cbbfa50374b9">

# Bouwen

Meerdere lagen van Partner kaartjes om het 3d effect na te bootsen.

```html
<ul>
    {#each data.websites as website}
      <SpikePartner {website} layer="front" />
    {/each}
  </ul>

  <ul class="bg">
    {#each data.websites.reverse() as website}
      <SpikePartner {website} />
    {/each}
  </ul>
```

Met GSAP heb ik een scroll animatie proberen te maken, die vergelijkbaar is met de website van Melkweg.

```js
let tl = gsap.timeline({
      scrollTrigger: {
        trigger: "ul.bg",
        start: `-20% top`,
        end: `120% bottom`,
        scrub: 1,
        markers: false,
      },
    });
    tl.to("ul.bg", {
      y: 900,
    });
```

![image](https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/c0353042-0aaf-4b79-9cf4-b1d92b81d6eb)


In het kader van Brutalisme heb ik een 3d toren gebouwd.
Hierbij heb ik het perspectief property gebruikt en preserve-3d, om het gewenste effect te krijgen.

```html
<div class="tower">
    <div class="floor" />
    <div class="floor" />
    <div class="floor" />
```

```css
.tower {
        position: relative;
        top: -5rem;
        height: 250px;
        width: 250px;
        perspective: 300px;
    }

    .floor {
        position: absolute;
        border: 3px solid white;
        transform-style: preserve-3d;
        transform: rotateX(80deg);
        height: 100%;
        width: 100%;
        animation: 1s fold-out forwards;
    }
```

En dan iedere `.floor` naar beneden verplaatsen door gebruik te maken van de `nth-child(n)` css selector.
```css
.floor:nth-child(1n) {
        top: 0;
    }

    .floor:nth-child(2n) {
        top: 10px;
    }

    .floor:nth-child(3n) {
        top: 20px;
    }
```

![image](https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/fc2ed39e-a800-4866-944a-c78144a7f2e1)

Voor een algehele brutalist uitstraling heb ik geprobeerd een dominant patroon te implementeren.
Door meerdere `box-shadows` toe te passen krijgt te website een lijst.
```css
box-shadow: 0px 0px 0px 4px var(--c-background),
    0px 0px 0px 8px white,
    0px 0px 0px 12px var(--c-background),
    0px 0px 0px 16px white,
    0px 0px 0px 20px var(--c-background),
    0px 0px 0px 24px white;
```

![image](https://github.com/tom-2810/back-to-static-creative-coding/assets/112861614/87f6f4f0-84a5-42a3-a159-e0a67a786252)


## User Test