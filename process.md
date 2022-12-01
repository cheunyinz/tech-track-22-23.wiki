# Concept bedenken
In het begin gingen wij focussen op een onderwerp zoeken. Dit is best lastig. Ik ben in de eerste instantie van plan om iets te doen met reizen in combinatie met live data die ik kon halen uit een API die om de zoveel keer zelf refresh. Eerst dacht ik misschien iets met vliegtuigen maar dat kwam snel al uit naar iets als Flightradar 24. Daarnaast wilde ik ook iets functioneel maken wat je in de dagelijkse leven kan gebruiken. 

Toen herinnerde ik dat ik tijdens een vakantie wilde weten hoe druk de clubs waren in de stad. Op het internet kon ik moeilijk vinden welke clubs druk waren, vooral doordeweeks. Wij konden ook de Google maps functie gebruiken waarbij je real time kan zien hoe druk een club of bar is. Het nadeel hiervan is dat je dat per locatie kan zien wat betekend dat je eerst moet opzoeken welke clubs er zijn en dan voor elk club moest kijken. Het handigste zou zijn als je 1 overzicht heb van elk club en daarvan real time de drukte kon zien.

Hierdoor heb ik uiteindelijk besloten om een site te ontwikkelen waarbij je real time in 1 overzicht kan zien hoe druk elk bar / club is in de stad.

# Research
Om real time info te krijgen heb ik een API nodig. In de eerste instantie hoopte ik dat ik Google API kon gebruiken en dat zij die info geeft. Na het bekijken van hun documenten en Stackoverflow blijkt de Google API dat zelf niet te hebben. Daarnaast heb je voor de Google API beperkt functies als je er niet voor betaald. Dit is niet handig om te gebruiken.

Daarom zocht ik verder op Stackoverflow en andere bronnen voor een soort gelijk API. In Stackoverflow zag ik 2 soort gelijke API maar die kosten ook allemaal geld wat jammer is. Uiteindelijk zag 


## Async/Await are even cleaner than Promises
Één van de standaarden die ik heb toegepast is om Async/await te gebruiken boven op promises.
Voor mijn dropdown menu van landen heb ik een tutorial gevolgd waarbij er uitgelegd werd hoe je REST Countries data api kan gebruiken voor in je selector. Hiervoor gebruikte hij Promises maar aangezien het cleaner is om async/await te gebruiken plus de rest van mijn code gebruikte ook async/await had ik het zelf omgezet zodat het consistent bleef en volgende de standaarden is.
![Code comparison](images/asyncjscode.png)

