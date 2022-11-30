# Database
In week 3 gingen wij starten met de database. Een database zorgt ervoor dat er data online opgeslagen kan worden en dat gebruikers diezelfde data kan opvragen. Voor dit project moesten wij MongoDB gebruiken. 

Voor mij was het nieuw om er mee te werken. In het begin ging ik kijken hoe ik het moest installeren en zag overal dat ze Mongoose gebruiken maar nadat er tijdens een live demo op school de extensie van MongoDB zelf werd gebruikt had ik dat gebruikt.Dit was achteraf gezien niet slim aangezien de support for MongoDB eigen extensie erg gelimiteerd is. Zo goed als iedereen gebruikte Mongoose waardoor voor hulp zoeken bij debuggen lastig is. 

Mijn webapplicatie kan zowel iets veranderen aan de MongoDB data base en iets eruit halen.

Een gebruiker kan bijvoorbeeld een trip toevoegen aan de database waarbij ik gebruik maakte van BodyParser om data vanuit de browser naar mijn server te krijgen en Multer om foto's te krijgen. De gebruiker vult dan een formulier in en upload een foto. Door middel van POST wordt het naar mijn server gestuurd en daar wordt eerst de foto omgezet in kleine bytes door middel van Multer en daarna wordt het toegevoegd in de MongoDB database door middel van insertOne. Naast het toevoegen kan je ook als gebruiker aanbevelingen krijgen. 

Hiervoor vult de formulier in waaronder de voorkeuren van de gebruiker waarbij die data dan door middel van GET naar mijn server komt en met query zoekt de database met de voorkeuren die de gebruiker heeft aangeven of er recommendations zijn die passen bij voorkeuren. Zo ja haal ik het uit mijn database en door middel van #Each in de template html toon ik de recommendations.

Ik heb voor nu alleen de aanbevelingen in mijn database die aangevuld kan worden door gebruikers en de data daarvan kan opgehaald worden door gebruikers op basis van hun voorkeuren.
Het was niet gemakkelijk om te begrijpen hoe je nou iets naar de data base kan sturen en wat eruit kan terug halen maar na vele YouTube video's een de live demo van Sonja was het toch gelukt. 

## Gebruikte bronnen
Accime, E. (2022). EsterlingAccime. Esterling Accime. https://www.youtube.com/c/EsterlingAccime
Raddy Dev. (2022). Raddy Dev. https://www.youtube.com/c/RaddyDev


