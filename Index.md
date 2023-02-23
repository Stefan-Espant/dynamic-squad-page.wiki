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

