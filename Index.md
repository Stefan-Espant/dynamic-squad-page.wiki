## Analyseren

Deze leertaak begonnen we in groepen van vier mensen en startten we met het brainstormen d.m.v. een mindmap op een flipover formaat. Hierop plakten we allemaal post-its en gaven we aan hoe je mensen kan sorteren. Dat kan extact op basis van absolute en objectieve feiten, maar ook ambigue waarbij meerdere factoren kunnen spelen.

<img width="492" alt="Schermafbeelding 2023-02-16 om 15 26 02" src="https://user-images.githubusercontent.com/89298385/219393805-869e1722-8893-4a94-867b-4b11f9b7583c.png">
<img width="453" alt="Schermafbeelding 2023-02-16 om 15 26 11" src="https://user-images.githubusercontent.com/89298385/219394064-24791b47-d2f7-4f54-a2c1-2181c2151ba4.png">

## Ontwerpen

Na het brainstormen maakte ik diverse schetsen voor de interface waarin de data in een omgeving kan worden gepresenteerd. Ik had meerdere manier geschetst en koos hieruit een categorie: koffie, thee en water. Welke drank wordt er op school het liefst door studenten genuttigd? Hierbij kunnen studenten worden geclassificeerd doormiddel van data. 

![Schermafbeelding 2023-02-16 om 15 25 18](https://user-images.githubusercontent.com/89298385/219393514-3642952f-0d12-4a43-864f-0a84546bf862.png)
![Schermafbeelding 2023-02-16 om 15 25 27](https://user-images.githubusercontent.com/89298385/219393521-3aa15148-c81b-46e6-b8f6-2fec08b2777f.png)

Naast het schetsen maakte ik ook een figma ontwerp waarmee ik het interface in grote lijnen opzette en het concept duidelijk weer liet geven. Een koffiezetapparaat waarmee de keuze kan worden vastgelegd en een footer waarin de studenten worden getoond.

[Figma ontwerp](https://www.figma.com/file/2tV6DNlD1yeO65y6I7i3Iu/sprint-7-squad-page?node-id=0%3A1&t=88SHyfDwOaAAmmb3-1)

## Bouwen

Voor het bouwen heb ik gekozen voor het koffiezetapparaat waarop gedrukt kan worden en er een geluidseffect vanaf komt. Deze zijn zowel extern als lokaal gekoppeld en worden uitgevoerd met behulp van de client-side Javascript. 

### html

De html is in dit project geïntegreerd in ejs waarmee broncode binnen een ejs bestand kan worden gebouwd en in het hoofdbestand een link kan worden geschreven om herhaling te voorkomen.

Zo ziet bijvoorbeeld het index bestand uit.
```ejs
<%- include('./partials/head.ejs') %>

<body>
    <%- include('./partials/nav.ejs') %>
<main>
    <section>
        <%- include('./partials/page-title.ejs') %>

        <%- include('./partials/coffee-machine.ejs') %>
    </section>
    <section>
        <%- include('./partials/squad-members.ejs') %>
    </section>
</main>

<%- include('./partials/foot.ejs') %>
```
Het bestand bevat op deze manier veel koppelingen, maar de html ziet er binnen deze links hetzelfde eruit als bij normale html-bestanden.

Zo is bijvoorbeeld de `head` sectie en de opmaak voor het koffiezetapparaat eruit:

```ejs
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><%= squad.name %> · Overzichtspagina</title>
    <link rel="stylesheet" href="./styles/main.css">
    <link rel="icon" type="image/png" href="https://itchy-pig-petticoat.cyclic.app/images/2020-Espant-logo-vignet-wit-256x256.png">
    <script type="module" src="./scripts/script.js" defer></script>
</head>
```

```ejs
<div class="coffee-machine">
            <div class="body">
                <div class="module">
                    <div class="display">
                        <ul>
                            <li>
                                <button a id="coffeeEvent">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="18" fill=""><path fill="" fill-rule="evenodd" d="M9.018.602A5.176 5.176 0 0 0 6.612 0C2.96 0 0 3.947 0 8.816c0 2.904 1.053 5.48 2.677 7.086 2.356-1.13 3.685-3.85 2.906-6.52A7.722 7.722 0 0 1 9.018.602Zm-4.311 16.66a5.102 5.102 0 0 0 1.905.37c3.652 0 6.613-3.947 6.613-8.816 0-2.682-.9-5.085-2.317-6.702a5.517 5.517 0 0 0-3.209 6.65c.965 3.308-.382 6.672-2.992 8.497Z" clip-rule="evenodd"/></svg>
                                    Koffie
                                </button>
                            </li>
                            <li>
                                <button id="teaEvent">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" fill=""><path fill="" fill-rule="evenodd" d="M17.584 14.886c-.28-2.879-1.23-7.367-4.318-10.456C8.386-.45.012.012.012.012S-.45 8.386 4.43 13.266c3.489 3.489 8.763 4.247 11.487 4.396-1.427-4.641-8.57-11.784-8.57-11.784 2.847.533 7.761 4.945 10.237 9.008Z" clip-rule="evenodd"/></svg>
                                    Thee
                                </button>
                            </li>
                            <li>
                                <button  id="waterEvent">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="12" height="18" fill=""><path stroke="" stroke-width="2" d="M11 12a5 5 0 0 1-10 0c0-1.765.916-4.596 2.144-7.053.606-1.21 1.257-2.268 1.853-3.006.3-.37.561-.631.773-.79.118-.09.194-.127.23-.142.036.015.112.052.23.141.212.16.474.42.773.79.596.739 1.247 1.796 1.853 3.007C10.084 7.404 11 10.235 11 12Z"/></svg>
                                    Water
                                </button>
                            </li>
                        </ul>
                    </div>
                </div>
                <div class="dispenser">
                    <div class="left-dispenser">
                        <div class="left-dispenser-output"></div>
                    </div>
                    <div class="right-dispenser">
                        <div class="right-dispenser-output"></div>              
                    </div>
                </div>
                <div class="mugholder">
                    <div class="mug">
                        <div class="mugear">
                        </div>
                    </div>
                    <div class="mugplatform">
                </div>
            </div>
        </div>
        <p>Tip: zet je geluid aan.
            <svg xmlns="http://www.w3.org/2000/svg" width="23" height="16" fill="none"><path fill="" fill-rule="evenodd" d="M6.16 12.134a1 1 0 0 0-.5-.134H1a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1h4.66a1 1 0 0 0 .5-.134l4.581-2.645a1 1 0 0 1 1.5.866v11.826a1 1 0 0 1-1.5.866l-4.58-2.645ZM17.932.242a.828.828 0 0 1 1.17 0c4.285 4.285 4.285 11.231 0 15.516a.828.828 0 1 1-1.17-1.17 9.316 9.316 0 0 0 0-13.175.828.828 0 0 1 0-1.17ZM13.242 4.104a.828.828 0 0 1 1.17 0 5.51 5.51 0 0 1 0 7.792.828.828 0 1 1-1.17-1.17 3.854 3.854 0 0 0 0-5.451.828.828 0 0 1 0-1.17Z" clip-rule="evenodd"/><path fill="#647FB3" fill-rule="evenodd" d="M15.242 1.898a.828.828 0 0 1 1.17 0 8.63 8.63 0 0 1 0 12.204.828.828 0 1 1-1.17-1.17 6.975 6.975 0 0 0 0-9.864.828.828 0 0 1 0-1.17Z" clip-rule="evenodd"/></svg>     
        </p>  
        </div>
```

### css

Voor de CSS heb ik gebruik gemaakt van o.a. custom-properties, animaties & media-queries

custom-properties
```css
:root {
    /* Animations */
    --a-quick: 0.2s;
    --a-default: 0.3s;
    --a-medium: 0.6s;

    /* Colors */
    --c-default: #fafafa;
    --c-invert: #121212;
    --c-primary-0: #f0f2f4;
    --c-primary-25: #9bb3df;
    --c-primary-50: #647fb3;
    --c-primary-75: #294d90;
    --c-primary-100: #2e3f5f;
    --c-secundary-0: #e17878;
    --c-secundary-50: #bf3c3c;
    --c-secundary-100: #8b5a5a;
    --c-tertiary-50: #7d593b;
    --c-tea: #e7e2596a;
    --c-water: #82c0db;

    /* Layout */
    --w-dix: 10vw;
    --w-quarter: 25vw;
    --w-third: 33vw;
    --w-half: 50vw;
    --w-full: 100vw;
    --h-full: 100vh;

    /* Units */
    --u-nano: 0.1em;
    --u-micro: 0.25em;
    --u-small: 0.375em;
    --u-medium: 0.5em;
    --u-default: 1em;
    --u-large: 2em;
    --u-round: 50%;
}
```

animaties
```css
@keyframes liquid {
  0% {
    height: 0em;
  }

  2% {
    height: 1em;
  }

  98% {
    height: 1em;
  }

  100% {
    height: 0em;
  }
}
```

layout
```css
/* Media queries for height */
@media (min-height: 10em) {
  section:first-child {
    min-height: 40em;
  }

  .coffee-machine {
    top: var(--u-large);
    bottom: unset;
  }
}

@media (min-height: 40em) {
  .coffee-machine {
    top: unset;
    bottom: 10vh;
  }
}

@media (min-height: 48em) {
  section:first-child {
    height: 70vh;
  }

  .coffee-machine {
    top: unset;
  }
}

@media (min-height: 65em) {
  section:first-child {
    height: 70vh;
  }
}

/* Media queries for width */
@media (min-width: 48em) {
  body {
    overflow-y: auto;
  }

  h1 {
    display: block;
  }

  section:first-child h2 {
    display: block;
  }

  .coffee-machine {
    height: fit-content;
    left: 75%;
    transform: translate(-75%);
    bottom: unset;
    top: 4em;
  }

  .squad-members ul {
    width: 66vw;
    position: relative;
  }
}

```

### javascript

#### client-side
Bij de javascript aan de client-side heb ik de instellingen gemaakt die de animaties activeert van het koffiezetapparaat. 

Inladen van de geluidseffecten
```js
const coffeeAudio = [
  new Audio(
    "https://nichtrijder.pepijnblom.com/sounds/krijg%20nou%20een%20bakkie%20pleur.mp3"
  ),
  new Audio("./assets/audio/de-eerste-indruk-is-romig.mp3"),
];
const teaAudio = new Audio("./assets/audio/cup-of-tea.m4a");
const waterAudio = new Audio("./assets/audio/water.m4a");

const liquid = document.querySelector(".liquid");
const dispenser = [
  ".left-dispenser-output",
  ".right-dispenser-output",
];
```

Het klik event en de willekeurige keuze welk koffie geluidsfragment er afgespeeld mag worden dankzij de `Math.random` methode.
```js
addEventListener("click", (event) => {
  const { target } = event;

  if (!target.matches("button")) return;

  switch (target.id) {
    case "coffeeEvent":
      playCoffee();
      break;
    case "teaEvent":
      playTea();
      break;
    case "waterEvent":
      playWater();
      break;

    default:
      break;
  }
});

function playCoffee() {
  const randomIndex = Math.floor(
    Math.random() * coffeeAudio.length
  );
  const randomAudio = coffeeAudio[randomIndex];
  randomAudio.play();
  setDispencerClass("coffee");
}

function playTea() {
  teaAudio.play();
  setDispencerClass("tea");
}

function playWater() {
  waterAudio.play();
  setDispencerClass("water");
}
```

De uitvoer van de animatie die ook de functie regelt die de class weg haalt na een vertraging van 12 seconden.
```js
function setDispencerClass(drink) {
  dispenser.forEach((dispenserSelector) => {
    const dispenserElement = document.querySelector(
      dispenserSelector
    );
    dispenserElement.classList.add("liquid", drink);
    setTimeout(
      () =>
        dispenserElement.classList.remove("liquid", drink),
      12000
    );
  });
}
```

#### server-side

Voor de server-side heb ik met behulp van Node en Express de squads proberen in te laden.

```js
// Haalt de API gegevens op uit de bovenste laag: de root.
const url = "https://whois.fdnd.nl/api/v1/";
```

Ook hebben we voor gezorgd dat de squad-members alfabetisch gesorteerd worden op achternaam.
Dat wordt met onderstaande code geregeld:

```js
  // Filter uit de squads
  squads = squads.filter((item) =>
    item.slug.startsWith("squa")
  );

  if (!id) id = squads[2].id;
  if (!direction) direction = "ASC";
  await getSquad({
    id,
    orderBy: "surname",
    direction,
  }).then((response) => (squad = response));

  response.render("index", {
    squads,
    squad,
    members: squad.members,
  });
});
``` 

## Integreren

Om een voorvertoning te krijgen heb ik in de terminal van Visual Studio Code met diverse commando's gewerkt. Om te beginnen en Node te initialiseren gebruikte ik `npm init`. Npm staat voor Node Package Manager omdat Node zelf een mastodon van een mappenstructuur is. Enfin, om te starten gebruikte ik `npm install`. Zodra ik een object had ontwikkelt gebruikte ik `npm start` om mijn resultaat in de browser te kunnen weergeven. Uit dit commando kreeg ik een link genaamd: localhost met een vier cijferige code waarop ik mijn product kon zien.

Voor het integeren maakte ik net als bij het visitekaartje gebruik van de app cyclic om mijn overzichtspagina live te zetten. 
Binnen dit platform koppelde ik mijn repository aan een nieuwe willekeurige URL namelijk:

[https://blue-proud-hare.cyclic.app/](https://blue-proud-hare.cyclic.app/)

## Testen

Tijdens het testen heb ik getest op performance en accessibility.

### Performance
Omdat er veel gebruik is gemaakt van Javascript zou de kans bestaan dat het consequenties kunnen hebben op de performance van de browser van gebruikers en uiteindelijk het apparaat waarop de website gepresenteerd word. Uit een Lighthouse analyse bleek dit gelukkig niet het geval en werd het beloont met een score van 100. 

![Schermafbeelding 2023-02-23 om 14 11 52](https://user-images.githubusercontent.com/89298385/220917099-439c7f23-2f96-4b8a-a0c1-e427d9de46cc.png)

![Schermafbeelding 2023-02-23 om 14 12 16](https://user-images.githubusercontent.com/89298385/220917102-c0abc9ee-fbbf-4539-94ce-5c8a1e91e690.png)

### Accessibility
Tevens testte ik op toegankelijkheid. Hoe toegankelijk is mijn overzichtssite? Naast het toepassen van eigen focus states liet ik mijn site voorschotelen aan de Lighthouse tool van Google. Daaruit kwam een score van 97. Vrijwel uitstekend op een fout na. De contrast verhouding van de lijst elementen waarop studenten te zien zijn voldoet niet aan de richtlijnen waar de kaarten binnenkomen. Dat klopt absoluut vanwege het feit dat ze van een opacity 0 naar 1 gaan, maar zodra ze binnen zijn en hun transparantie weg is voldoen ze uiteindelijk daar wel aan.

![Schermafbeelding 2023-02-16 om 15 11 56](https://user-images.githubusercontent.com/89298385/219393217-9f4097a6-c1fc-47d2-92bf-a7ffe691da86.png)

Tot slot heb ik mij gefocust op de kleurcontrasten van titels en teksten. Ik wilde dat deze teksten voldoen aan de WCAG AAA richtlijn. Een contrast verhouding van 7:1 moest van mij minimaal. Op de onderstaande afbeeldingen van het programma Colour Contrast Analyser is goed weergegeven dat de kleuren daaraan voldoen. 

![Schermafbeelding 2023-02-23 om 14 23 20](https://user-images.githubusercontent.com/89298385/220919724-074277c2-483f-4dee-8721-3de972db6d72.png)

![Schermafbeelding 2023-02-23 om 14 23 30](https://user-images.githubusercontent.com/89298385/220919731-513f4180-8797-4bb7-aa00-a8f71028f85d.png)

