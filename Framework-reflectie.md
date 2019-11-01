# Angular framework
Mijn applicatie heb ik gebouwd met behulp van het Angular framework. Angular zorgt ervoor dat je op een makkelijke manier een dynamische website kan bouwen. Het framework werkt met typescript, hiermee had ik voorheen nog nooit mee gewerkt en dit moest ik dus eerst nog leren.

## Wat doet het framework
Het framework zorgt ervoor dat je dynamische data kan vertonen in de client. Doormiddel van dit framework kan de gebruiker met de frontend interacteren en de data aanpassen. Aan de hand van routing kan je met dit framework html injecteren in de DOM wanneer deze informatie vertoond dient te worden aan de gebruiker.

## Waarvoor heb ik het gebruikt
Het Angular framework is voor mij heel handig omdat ik goed gebruik kan maken van de routing, dit heb ik ingezet om overzichten van items te genereren wanneer een gebruiker een bepaald gebied op de kaart selecteert. De items worden in de html doormiddel van de *ngfor functie ingeladen, deze functie loopt door mijn objecten heen en serveert deze aan de browser.

## Problemen
Angular en Typescript waren voor mij nog nieuw terein, ik liep dus al snel tegen problemen aan. Wat ik gewend was van andere talen was het kunnen toevoegen van een query wanneer er een http.get request werd verstuurd doormiddel van de query in een variable te zetten en deze variable als parameter mee te geven in je request. In angular werkt dat niet op die manier en ik heb tot nu toe nog geen nette manier gevonden om dit op te lossen, nu wordt de data opgehaald aan de hand van de api url met daarachter de query.

Ook liep ik vast op het verwerken van de opgehaalde data, deze werd doormiddel van een promise verwerkt en gepushed in een array, echter wanneer ik hier overheen wou loopen ging dit niet, later kwam ik erachter dat dit asynchroon loop van de rest en ik moest dus een callback functie gebruiken waarin ik de data ging loopen.
