# Javascript

Dit was het eerste keer dat ik JS gebruikte voor een server. In principe was ik bekend met de basis maar toen moesten we met Async, promises, en API's werken. In het begin was het voor mij nog een raadsel hoe een API eruit ziet todat ik er achter kwam dat het soms gewoon een ingebouwd stuk code is.

In het begin wilde ik als web api de geolocation web api en reverse geo coding api gebruiken maar dit was lastig. De geolocation api werkte wel dus ik kreeg wel de lat and long maar daar had ik niet veel aan. Door middel van de reverse geocoding wordt de lat en long omgezet in een adres maar hoe dat moest wist ik niet. Ik probeerde het op te zoeken op het internet maar ik kon geen goede bronnen vinden aangezien ik ook niet precies wist hoe ik het moest opzoeken. Na dagen puzzelen zonder enige resultaat heb ik besloten om met een andere web api te werken.

## localstorage web api

Voor mijn app heb ik de local storage web api gekozen om value van de ene naar de andere pagina te overbrengen.
Bij de registratie pagina kan de gebruiker aangegeven in welk land hij of zij zich nu bevind. Dit data wordt dan lokaal opgeslagen in de browser van de gebruiker. Op de tweede pagina wordt die data weer gebruikt bij de radio buttons als value. Gebruiker kan dan kiezen om locaties te krijgen in eigen land, hetzelfde continent of globaal. 

Het was een uitdaging om de juiste info op de juiste plek te krijgen maar door de hulp van student assistent Sam is het wel gelukt.

## REST Countries data api

Om de lijst van landen te krijgen heb ik de REST Countries data api gebruikt. Hierdoor hoefde ik niet alle landen zelf handmatig invullen.
In principe was het vrij simpel om deze api werkend te maken. Ik gebruikte een YouTube tutorial die ik van Danian had doorgestuurd gekregen en het verliep goed. Eerst moet ik de data uit de api fetchen(ophalen) via de client side Javascript en daar ging ik ook gelijk die data omzetten in een json en dat dan direct in een < option > element plaatsen waarbij het dan vervolgens in mijn html wordt toegevoegd.

## Bronnen:

- MongoDB. (2022). Query and Projection Operators — MongoDB Manual. Geraadpleegd op 18 maart 2022, van https://docs.mongodb.com/manual/reference/operator/query/
- MDN. (2022, 18 februari). Window.localStorage - Web APIs | MDN. MDN Web Docs. Geraadpleegd op 18 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
- Haritha Computers & Technology. (2019, 13 maart). local storage javascript pass dropdown select option value to next page [Video]. YouTube. https://www.youtube.com/watch?v=0fYuREeRCAo&t=1s
- Coding Journey. (2018, 11 juli). REST Countries API [Video]. YouTube. https://www.youtube.com/watch?v=THZyM2z8s-o&t=3939s
