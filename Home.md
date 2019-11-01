# Frontend applications Wiki

## 15-10
In de ochtend een presentatie van Danny gekregen waarin hij blok Tech in 1 uur tijd heeft samengevat, in de presentatie werd uitgelegd waarmee we allemaal gaan werken tijdens de aankomende 6 weken.

Na de presentatie moesten we ons inschrijven voor een framework, mijn keuze viel op vue maar helaas waren de slots voor dit framework al vol. Ik heb uiteindelijk gekozen om met Angular aan de slag te gaan.

We zijn met alle mensen die het framework Angular gebruiken samen gaan zitten en zijn aan de slag gegaan met het draaien van een [setup](https://angular.io/guide/setup-local). Nadat de setup goed draaide ben ik aan de slag gegaan met de [heroes tutorial](https://angular.io/tutorial) van Angular, ik ben tot het eind van stap 3 gekomen voor deze dag. Vandaag heb ik geleerd hoe je met Angular aan de hand van componenten data kan vertonen en hoe je data kan aanpassen doormiddel van een text input field.

## 16-10
Aan het begin van de dag ben ik aan de slag gegaan met het verzinnen van een concept. Voor het verzinnen van mijn concept heb ik inspiratie opgedaan door de [collectie](https://collectie.wereldculturen.nl/#/query/6528220d-84a9-4d4d-b0c9-651f05585d72) te bekijken.

### Concept
Mijn concept gaat over volkeren in zuid Amerika, aan de hand van een kaart kan je zien waar deze volkeren geleefd hebben doormiddel van pins. Wanneer de gebruiker op de pin klikt krijgt de gebruiker informatie over het volk te zien en krijgt hij de mogelijkheid om een kijkje te nemen in hoe dat volk geleefd heeft. 

Wanneer de gebruiker een volk heeft gekozen om te bekijken komt hij in een "kijkdoos" terecht waarin items worden vertoond. Deze items zijn opgedeeld in categorieën en de gebruiker kan dus items op basis van categorie filteren.

Een item bestaat tenminste uit
* Afbeelding
* Item label
* Omschrijving item
* Link naar item

### Concept pitch
Nadat ik mijn concept op papier had gezet en een paar schetsen had gemaakt mocht ik mijn concept gaan pitchen bij de opdracht gever.

De feedback die ik kreeg was dat ik moest letten op taalgebruik, in de eerste versie van mijn concept verwees ik naar volkeren door gebruik te maken van het word "stam" dit is niet het correcte woord om te gebruiken, dit heb ik dus ook gelijk aangepast.

### Angular framework
Na het pitchen van mijn concept ben ik verder gegaan met de Angular tutorial en heb ik geleerd hoe je routing kan gebruiken om verschillende items op een pagina te kunnen laden.

### Sparql
Om 2 uur kregen we een college over Sparql waarin ons werd uitgelegd hoe we met Sparql data uit de database konden halen. Aan de hand van verschillende voorbeelden werd uitgelegd hoe de syntax werkt en hoe we prefixes konden gebruiken om makkelijker verwijzingen te kunnen maken. 

## 17-10
Vandaag ben ik thuis aan de slag gegaan met het opzetten van mijn concept website. Ik heb een eerste begin gemaakt met het inzetten van de kaart.

### Google maps API
Ik begon met het bestuderen van de google maps API, hiervoor heb ik deze [tutorial](https://www.youtube.com/watch?v=Zxf1mnP5zcw) gekeken. Echter kwam ik tijdens het volgen van de tutorial erachter dat er niet meer gratis gebruik gemaakt kon worden van de Google API, er moest een billing account opgezet worden waaraan je je credit card moest koppelen. Google API viel dus voor mij af en ik ben gaan kijken naar een vervangende API.

### Leaflet
Tijdens het zoeken naar een vervanging voor de Google maps API kwam ik Leaflet tegen, dit zag er veel beloven uit en ik kon met de kennis die ik had opgedaan door het kijken van de Google maps API tutorial en de [Leaflet tutorial](https://leafletjs.com/examples.html) al snel een werkende map met pins en popups maken.

### Github
Nadat ik de Leaflet map werkend had ging ik aan de slag met het koppelen van mijn locale project met een remote repository op Github. Ik werk al geruime tijd met Github en kon zonder problemen mijn locale project met Github koppelen.

### Bitbucket koppelen
Nadat ik mijn locale project had gekoppeld met mijn Github repository en mijn eerste push had gedaan heb ik mijn repo gekoppeld aan mijn Bitbucket account. Dit heb ik gedaan zodat ik kon werken met SourceTree.

### SourceTree
Na het koppelen van mijn Github repository met mijn Bitbucket account heb ik mijn Bitbucket gekoppeld aan SourceTree, met SourceTree kan je makkelijk zien welke pushes zijn gedaan, door wie de pushes zijn gedaan en wat er precies gepushed is. SourceTree vind ik een fijn programma mee te werken aangezien ik dit tijdens mijn stage veel heb moeten gebruiken.

## 18-10
Voor vandaag is mijn doel om data op te halen uit de API aan de hand van mijn SPRQL query.

### Ophalen van data uit de API
Ik ben begonnen met het lezen van de code snippet van Laurens waarin hij met het framework Vue data ophaalt uit de API. Deze logica probeerde ik vervolgens toe te passen op het Angular framework. Al snel kwam ik er achter dat het niet hetzelfde werkte als bij Vue, hier kon namelijk de Query opgeslagen worden in een variable en meegegeven worden in de http.get request als parameter, dit werkte niet in Angular.

Iedereen uit de angularities groep liep tegen hetzelfde probleem aan en we besloten om onze krachten te bundelen en samen te zoeken naar een oplossing. Na een tijdje van tegen muren aanlopen hadden we besloten om de query in de API query editor uit te voeren en de results als json terug te laten komen naar de browser, vervolgens hebben we de URL gepakt en die in onze code in de http.get meegegeven.

## 28-10
Vandaag heb ik geprobeerd om vanuit een lokaal opgeslagen json bestand vectoren weer te geven op mijn leaflet map met behulp van [geojson.io](http://geojson.io/)

### GeoJson
Met geojson kan je makkelijk vectoren op een map tekenen, hier kan je dus bijvoorbeeld gebieden mee afbakenen. Wanneer je een vector getekend hebt op de kaart krijg je json data terug. Elk puntje dat je hebt gezet is voorzien van een lang & lat en elke vector word meegegeven als "feature".

Na het getekend hebben van een aantal vectoren heb ik een locale file aangemaakt genaamd geojson.json, uit deze file moet ik dus de data gaan fetchen om te kunnen vertonen op mijn leaflet map.

## GeoJson ophalen en verwerken
De data kon ik ophalen doormiddel van het uitvoeren van een http.get request op het pad waar ik de file had opgeslagen. Deze data moest ik vervolgens opslaan in een array om later te kunnen gebruiken, dit deed ik door voor elke "key" in de "data" de entry te pushen in mijn zojuist aangemaakte array.

Tot zover lukte het mij zonder problemen, wat ik nu moest doen was het loopen door de array. Dit kreeg ik niet voor elkaar en kon ook niet achterhalen waarom ik niet door de array heen kon loopen. In de console log stond namelijk wel data in de array maar wanneer ik iets in mijn for loop wou loggen kwam er geen resultaat.

## 29-10
Vandaag ben ik ziek uit bed gestapt, ik heb geprobeerd om de data die ik ophaal met mn SPRQL query te verwerken maar ik kreeg vandaag niks voor elkaar. Morgen moet ik dus wat werk gaan inhalen.