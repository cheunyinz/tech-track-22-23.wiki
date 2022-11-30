# Component

## Feature
De main feature van mijn app is dat de gebruiker aanbevelingen krijgt voor plekken dat die heen kan gaan op basis van de voorkeuren die de gebruiker geeft.
Voor FED heb ik tijdens het registeren dat je als gebruiker je huidige land van afkomst kan aangegeven. Hierbij maak ik gebruik van de RESTCountry DATA api om alle landen en de continent info te krijgen. Daarna kan je als gebruiker de voorkeuren aangeven. Hierbij kan je o.a. aangeven waar je op vakantie wil, bijvoorbeeld in eigen land, hetzelfde continent, of globaal. Dit is op basis van wat de gebruiker tijdens het registeren heeft aangegeven. 

Door middel van de localstorage web api heb ik de data qua afkomst van de gebruiker lokaal opgeslagen waarbij er dan vervolgende op de volgende pagina zijn data weer opgehaald kan worden.

Gebruikers kunnen daarnaast ook zelf recommendations toevoegen op de website.

### Progressive enhancement
Mijn progressive enhancement heb ik toegevoegd bij de feature dat je een trip kan toevoegen. Zonder JS kan je gewoon een trip toevoegen maar met JS krijg je ook een pop up na het trip toevoegen zodat je als gebruiker weet dat er een trip is toegevoegd.


## Gebruik van zoekfunctie
Aangezien ik elk aanbeveling handmatig erin moest zetten heb ik maar een aantal bestemmingen.
De volgende combinaties heeft de meeste bestemmingen.

1. Zorg ervoor dat je bij "Current location" voor Korea(Republic of) kies.
2. Bij de preference kan je de volgende combinaties kiezen:

- Who is going = Couple
- Type of trip = City
- Budget = Reasonable

Bij "Where do you want to go?" kan je varieren.
