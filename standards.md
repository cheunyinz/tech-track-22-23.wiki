# Coding Standards
Voor codes zijn er bepaalde standaarden die je het beste kan hanteren. Deze standaarden zorgen ervoor dat de code begrijpelijker wordt voor andere mensen.
Tijdens Front-end les en een artikel van Ryan Mcdermott heb ik wat standaarden geleerd en toegepast op mijn eigen Javascript code.
Veel van de principes waren niet van toepassing voor de codes die ik schreef maar een aantal wel die ik ook heb toegepast.

Een aantal principes wat ik heb toegepast zijn:
- Remove duplicate code
- use searchable names
- use meanningful and pronounceable variables names

## Async/Await are even cleaner than Promises
Één van de standaarden die ik heb toegepast is om Async/await te gebruiken boven op promises.
Voor mijn dropdown menu van landen heb ik een tutorial gevolgd waarbij er uitgelegd werd hoe je REST Countries data api kan gebruiken voor in je selector. Hiervoor gebruikte hij Promises maar aangezien het cleaner is om async/await te gebruiken plus de rest van mijn code gebruikte ook async/await had ik het zelf omgezet zodat het consistent bleef en volgende de standaarden is.
![Code comparison](images/asyncjscode.png)

## Function names should say what they do
Een andere standaard is om functies namen te geven voor wat zij doen. Dit is een belangrijk standaard die ik ook heb toegepast. Hierbij heb ik bijvoorbeeld werkwoorden toegepast in de naam zodat het ook 
letterlijk zegt wat het doet. Bijvoorbeeld "closingPopup" want hierdoor weet een ander programmeur gelijk wat het doet en het is logisch.


## Sources
- R. (2017). GitHub - ryanmcdermott/clean-code-javascript: Clean Code concepts adapted for JavaScript. GitHub. Geraadpleegd op 25 maart 2022, van https://github.com/ryanmcdermott/clean-code-javascript