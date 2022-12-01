# Concept bedenken
In het begin gingen wij focussen op een onderwerp zoeken. Dit is best lastig. Ik ben in de eerste instantie van plan om iets te doen met reizen in combinatie met live data die ik kon halen uit een API die om de zoveel keer zelf refresh. Eerst dacht ik misschien iets met vliegtuigen maar dat kwam snel al uit naar iets als Flightradar 24. Daarnaast wilde ik ook iets functioneel maken wat je in de dagelijkse leven kan gebruiken. 

Toen herinnerde ik dat ik tijdens een vakantie wilde weten hoe druk de clubs waren in de stad. Op het internet kon ik moeilijk vinden welke clubs druk waren, vooral doordeweeks. Wij konden ook de Google maps functie gebruiken waarbij je real time kan zien hoe druk een club of bar is. Het nadeel hiervan is dat je dat per locatie kan zien wat betekend dat je eerst moet opzoeken welke clubs er zijn en dan voor elk club moest kijken. Het handigste zou zijn als je 1 overzicht heb van elk club en daarvan real time de drukte kon zien.

Hierdoor heb ik uiteindelijk besloten om een site te ontwikkelen waarbij je real time in 1 overzicht kan zien hoe druk elk bar / club is in de stad. Dit is gefocust op jongeren / toeristen die in de weekend uitgaan in Amsterdam. 

# Research
Om dit te laten werken was het belangrijk dat ik een api kon vinden die real time drukte geeft. Eerst ging ik kijken of ik de Google map api kon gebruiken gezien ze die functie zelf gebruiken. Na wat research kwam ik via Stackoverflow achter dat het niet kan en dat de Google api dat niet heeft. Daarna ging ik kijken naar alternatieven. Op het internet kwam ik bij 2 verschillende api die hetzelfde functie hebben maar helaas kosten beide geld. Daarna ging ik kijken naar Github repo van mensen die een crawler hebben gemaakt die ook hetzelfde doet. Hierbij waren twee nadelen. Allereerst waren ze meestal geschreven in Python, hier heb ik geen verstand van dus dat ging ik skippen omdat ik ook niet veel tijd had om het te leren. Er waren ook JS crawlers maar daarvoor had ik een Google API Key nodig wat ook geld kost dus dat was ook geen optie. Uiteindelijk kwam ik tot de conclusie dat ik voor dit project geen live data kan gebruiken omdat het of geld kost of in een andere programeer taal is geschreven waarmee ik nooit heb gewerkt. 

Uiteindelijk heb ik besloten om mijn eigen data set te maken met de data van Google Busy stats. 


# Data set maken
Allereerst ging ik een data set maken. Dit deed ik een een json bestand. Gezien ik met tijd moest werken moet ik een keuze maken hoe ik het ga formuleren. De dag en tijd kon ik in 2 manier formulieren. Ik kan zeggen dat vrijdag van 00:00, 01:00, 02:00, 21:00, 22:00 is of ik kan het vrijdag avond noemen en dan de tijd beginnen van 21:00 tot en met 02:00 zaterdag. Gezien het specifek voor het uitgaan is heb ik gekozen voor de tweede keuzen. Dit is logischer en ook makkelijker omdat als de jongeren bijvoorbeeld een drankje hebben gedaan misschien niet weten welk dag en tijd het is. Daarnaast doet Google Maps ook de tweede keuze. 

# Design   
Nadat de data set af was ging ik in Figma een Hi-Fi schets maken. Dit was bedoeld om puur een richtlijn te hebben. 
![Hifi design](images/hifi.png)



# Programmeren
Nadat de design en data set af was begonnen ik met het coderen. Tijdens het programmeren ging ik per onderdeel programmeren.


## Filter systeem

 Allereerst ging ik focussen op de filter systeem. Eerst dacht ik eraan om de tijden te filteren met D3. Dit was moeilijk dus uiteindelijk vroeg ik Vicent om hulp. Hij gaf aan dat ik beter eerst de data kan filteren tot een nieuw object en die dan doorgeven aan D3. Dit was een ander manier van aanpak maar wel een logische. 

Het was niet gemakkelijk om te doen omdat mijn data set uit een array bestaan met objecten met daarin een array van objecten en die nested object had ik nou net nodig. Na uren research en proberen kwam ik uit op deze bron dit het oploste. 

https://stackoverflow.com/questions/51650390/filter-nested-array-in-object-array-by-array-of-values

## Sorteer systeem
Nadat het filteren het deed ging ik verder met de sorteer systeem. Dit was ook niet gemakkelijk maar met hulp van Youtube video's en docenten was het wel gelukt.

## Animatie barchart
Nadat de filter en sorteer systeem het deed wilde ik de barchart animeren. Dit was niet gemakkelijk omdat er niet zoveel voorbeelden / hulp waren van voor Gsap en de voorbeeld van Robert was moeilijk te begrijpen. Uiteindelijk heb ik aan Robert voor hulp gevraagd en hij gaf aan dat ik de enter, update, exit methode moest gebruiken en dan specifiek de update functie. Na zijn uitleg was het gelukt.

## Leaflet map
Nadat de hele barchart af was ging ik verder met de map waarbij je kan zien hoe druk het is per locatie. Eerst ging ik wat inspiratie zoeken van hoe ik laat zien hoe druk een plek is. Uiteindelijk heb ik gekozen om het te laten zien door middel van color coding en een animatie op basis van hoe druk het is, hoe drukker een plek hoe groter de animatie wordt.

Leaflet kreeg ik eigenlijk al vrij snel werkend. Ik kon al best snel een marker zetten maar dit was maar het begin. Daarna moest ik alle markers neerzetten van elk locatie. Daarna moest ik elk marker een kleur geven op basis van de drukte. Met de tip van Laura heb ik ervoor gekozen om de markers een bepaald class te geven en daarmee alles stylen en animeren. 

Ik ging ook een optie toevoegen waarbij als je op een marker klikt dat je op een knop kan klikken waardoor je gelijk een route beschrijving krijgt. Dit was nog moeilijker dan ik had verwacht gezien je met een Google maps link verschillende opties kan geven voor wat het kan doen. Uiteindelijk met verschillende dingen uitproberen is het wel gelukt.

Als laatst wilde ik de map ook een andere thema geven, het liefst een donker map. Hiervoor ging ik op het internet verschillende sites opzoeken en het was moeilijk dan ik dacht. Veel themas kosten geld en had je een appart API key voor nodig. Uiteindelijk heb ik toch een gratis variant kunnen vinden.


## Refactoren 
In de laatste week waren mijn functies zo goed als af. Nu moest ik nog mijn code refactoren. Allereerst ging ik bij elk functie parameters gebruiken. Eerst deed ik dat niet en waren de functies niet echt herbruikbaar gezien ik eenn "vaste" variabele mee gaf. In het begin snapte ik niet waarom parameters moest gebruiken maar na een uitleg van Laura begreep ik het en ging ik alle nodige functies omzetten naar een parametische functie zodat het herbruikbaar werd.

Daarna ging ik ook global variabels die bij elkaar horen in 1 variabel zetten en een object ervan maken. Hierdoor kan ik beter de code lezen en variabelen terug vinden. 