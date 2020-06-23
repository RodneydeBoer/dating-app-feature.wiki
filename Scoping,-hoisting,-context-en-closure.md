# Scoping, hoisting, context en closure


***

## Scoping?
De scope in jouw javascript code bepaald waar en wanneer functies, variabelen en objecten bereikbaar zijn bij het runnen van jouw script. Dus de bereikbaarheid van een variabelen hangt af van WAAR je hem aanmaakt.

### De 2 verschillende scopes
1.  Een variabele zit in een **globale scope** als het aangemaakt wordt en definieert wordt buiten alle functies. Deze variabele kan overal gebruikt worden vanaf iedere functie of locale scope.

2. Een variabele zit in een **Lokale scope** als het aangemaakt en defineert wordt binnen een functie. Deze variabelen zijn niet bereikbaar buiten de functie, dus vandaar de term lokale scope. 

### Voorbeeld:
`var messageGlobal = "Global scope"

function tellMessage() {
	var messageLocal = "Local scope";
}
		
console.log(messageGlobal);
console.log(messageLocal);`

