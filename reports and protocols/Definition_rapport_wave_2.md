# WAVE 2
## INTRODUCTIE

Tijdens wave 1 werden drie verschillende manieren van feedback getest: ledjes in de gitaar, een externe add-on en handschoenen met sensoren. Uit de gebruikerstesten bleek dat de ledjes in de gitaar de meest geschikte oplossing waren. Daarom werd besloten om hiermee verder te werken. In wave 2 bouwen we voort op deze keuze door verschillende plaatsingen en uitvoeringen van de ledjes te testen. Hierbij onderzoeken we vooral hoe de ledjes zo zichtbaar mogelijk gemaakt kunnen worden en hoe ze het best in de gitaar geïntegreerd kunnen worden, zonder het speelcomfort te beïnvloeden.

Uitgebreidere informatie over wave 1 kan u hier vinden: [rapport wave 1](Definition_rapport_wave_1.md) 

## ONDERZOEKSVRAAG
Bij Wave 2 zijn we verdergegaan met de meest veelbelovende methode uit Wave 1. Hierop hebben we verschillende iteraties gemaakt om te onderzoeken welke methode het beste werkt om de leds in de gitaar te verwerken. Hierbij staat de onderzoeksvraag: "Op welke manier kunnen de ledjes worden geplaatst in of aan de gitaar, dat het zicht voor de speler duidelijk is?" centraal.

## ONDERZOEKSMETHODE
Tijdens wave 2 hebben we opnieuw gebruikerstesten uitgevoerd bij personen die tot onze vooropgestelde doelgroep behoren. Hierbij werden de verschillende iteraties van de ledjes getest om te bepalen welke plaatsing en vormgeving het meest geschikt zijn tijdens het gitaarspelen. Op basis van hun ervaringen en feedback konden we de zichtbaarheid, het gebruiksgemak en de positionering van de ledjes verder evalueren en bepalen met welke oplossing we het best verder konden gaan.

Meer informatie over de uitgevoerde testen is hier terug te vinden: [Intervieuwprotocol wave 2](Definition_protocol_interviews-wave2.md) 




## IDEEGENERATIE
Tijdens deze wave hebben we ons voornamelijk gericht op het onderzoeken van de beste manier om de leds in de gitaar te integreren. Hierbij lag de nadruk op het bepalen van de meest geschikte plaatsing, zodat de leds tijdens het gitaarspelen goed zichtbaar zijn voor de gebruiker. We hebben verschillende aspecten onderzocht, waaronder de positionering van de leds, de mogelijkheden om hun zichtbaarheid te verbeteren door middel van eventuele afschuiningen, de kleur van de leds en het type leds dat het meest geschikt is voor deze toepassing.
<div align="center">
  <img src="../img/schets fret schuin.jpg" height="200">
  <img src="../img/schets ledjes bovenaan.jpg" height="200">
  <img src="../img/schets ledjes onderaan.jpg" height="200">
  <img src="../img/schets ledstrip.jpg" height="200">
</div>
Boverstaande afbeeldingen geven meerdere mogelijkheiden weer. 

### 1. LEDs in de gitaar of een ledstrip
<div align="center">
  <img src="../img/ledjes karton bovenkant.jpg" height="200">
  <img src="../img/ledjes hout bovenkant.jpg" height="200">
  <img src="../img/ledstrip bovenkant.jpg" height="200">
  <img src="../img/ledsteip zijkant.jpg" height="200">
  <img src="../img/Digitale 8 LED - Printplaat.jpeg" height="200">
</div>
Bij deze prototypes was het vooral belangrijk om te kijken naar de haalbaarheid. Hierbij werden twee opties vergeleken: een ledstrip en losse leds.

**Losse leds** bieden als voornaamste voordeel dat je ze direct op de exacte positie in elk vakje kunt plaatsen, wat handig is omdat de vakjes op een gitaarhals steeds smaller worden en dat ronde leds netter in boorgaatjes passen. In de praktijk weegt dit echter niet op tegen het enorme aantal draden dat hiervoor nodig is.

Een **ledstrip** biedt daarom een veel praktischer alternatief. Omdat de leds al onderling met elkaar verbonden zijn, neemt het geheel aanzienlijk minder ruimte in voor bedrading en bespaart het veel montagetijd. Hoewel de strip mogelijk op maat geknipt moet worden om de krimpende fret-afstanden te volgen, bleek deze optie voor het prototype veruit het meest haalbaar.

Met een **Digitale LED printplaat** kunnen alle 8 leds afzonderlijk qua kleur en helderheid kunt aangestuurd worden via slechts één enkele datapin (DIN) van een microcontroller zoals een Arduino, ESP32 of Raspberry Pi. Dit komt omdat elke WS2812B-led een eigen ingebouwde aansturingschip heeft. Deze oplossing is dus ideaal omdat het alle nodige voordelen bezit: de leds kunnen apart worden aangestuurd met maar 1 pin, dus er zijn minder draden nodig. En daarnaast kan het verschillende kleuren aannemen, omdat het RGB leds zijn (rood-groen-blauw en combinaties). Er is nog niet verder gekeken naar hoe het aangesloten moet worden, omdat dit onder elektronica valt, maar er zal hier in het 2de semester verder naar gekeken worden.


### 2. Positie van de lichtjes

Met dit prototype was het belangrijk om te onderzoeken hoe de positie van de leds de vingerplaatsing van de gebruiker beïnvloedt. Voor een zuivere klank zonder rammelende snaren (fret buzz) moet je tijdens het gitaarspelen je vinger zo dicht mogelijk tegen de onderste fret van het vakje plaatsen, zonder erop te drukken. We wilden daarom testen welke positie in de fret het meest intuïtief werkt en de juiste speeltechniek stimuleert.<br>
**Onderaan (net voor het fret):** de speler plaatst zijn vinger direct op de juiste plek, maar dekt het lampje wel af zodra de snaar wordt ingedrukt.<br>
**In het midden:** dit sluit aan bij traditionele positiestippen en biedt een goed compromis tussen zichtbaarheid en oriëntatie, al kan het beginners verleiden hun vinger te ver van de fret te zetten.<br>
**Bovenaan (net na de vorige fret):** het lampje blijft tijdens het spelen maximaal zichtbaar, maar het risico bestaat dat de speler zijn vinger onbewust te hoog in het vakje plaatst, wat een slechtere klank oplevert.<br>
<div align="center">
  <img src="../img/uitholling felle ledjes bovenkant.jpg" height="200">
  <img src="../img/uitholling felle ledjes zijkant.jpg" height="200">
  <img src="../img/uitholling zachte ledjes bovenkant.jpg" height="200">
  <img src="..//img/uitholling zachte ledjes zijkant.jpg" height="200">
</div>

Om de zichtbaarheid van de leds te verbeteren, hebben we ook onderzocht hoe we de hals van de gitaar hiervoor kunnen aanpassen. Hiervoor hebben we een afschuining aangebracht van het vakje, waardoor de afzonderlijke leds vanuit de zijkant duidelijker zichtbaar worden. Deze oplossing heeft echter ook een belangrijk nadeel: door het materiaal weg te nemen, vermindert de beschikbare ruimte aan de binnenkant van de hals. Hierdoor blijft er **minder plaats over voor de nodige elektronica**. Daarnaast heeft de hals van de gitaar een sterk afgeronde vorm, wat het toepassen van deze oplossing bemoeilijkt. Door deze afronding neemt de breedte van de hals af naarmate je verder naar de onderkant gaat. Wanneer we hier een afschuining aanbrengen, wordt de beschikbare breedte dus nog kleiner. Hierdoor moeten we ofwel de oorspronkelijke vorm van de hals aanpassen, ofwel de afschuining zeer beperkt houden zodat de breedte grotendeels behouden blijft.<br>
Het aanpassen van de vorm van de hals kan echter een negatieve invloed hebben op de gebruikerservaring, aangezien dit het **gevoel en de ergonomie tijdens het gitaarspelen kan veranderen.** Tijdens de gebruikerstesten gaf een van de gebruikers bovendien aan dat het vreemd aanvoelde dat de vingers op bepaalde plaatsen precies op niets terechtkwamen. Hoewel deze opmerking begrijpelijk is, is dit bij een gewone gitaar eigenlijk ook het geval. Bij het bespelen van een gitaar raken de snaren namelijk niet rechtstreeks de hals, maar rusten ze op de frets wanneer ze correct worden ingedrukt. Het is dus niet de bedoeling dat de vingers de hals rechtstreeks raken, maar dat ze voldoende druk uitoefenen om de snaar tegen de fret te drukken. Toch blijft de feedback van de gebruiker belangrijk.<br>
Hoewel de werking in principe overeenkomt met die van een gewone gitaar, kan de aanwezigheid van de leds en de aangepaste vorm ervoor zorgen dat de gebruiker de gitaar anders ervaart. Het is daarom belangrijk om niet alleen naar de technische werking te kijken, maar ook rekening te houden met de ervaring van de gebruiker.

Op de bovenstaande afbeeldingen wordt duidelijk dat ook de lichtsterkte van de leds een belangrijke rol speelt, zoals eerder al werd vermeld in wave 1. Het is belangrijk om een goed evenwicht te vinden tussen leds die voldoende fel branden om duidelijk zichtbaar te zijn en leds die niet te fel zijn voor de gebruiker.<br>
Wanneer we de verschillende prototypes vergelijken, zien we een duidelijk verschil tussen de kleinere en grotere leds. Bij de kleinere leds (afbeeldingen aan de rechterkant) is het amper zichtbaar of ze branden. Bij de iets grotere leds (afbeeldingen aan de linkerkant) is het veel duidelijker. Toch is het niet de bedoeling om gewoon de felst mogelijke leds te gebruiken. Wanneer de leds te fel branden, kunnen ze namelijk storend zijn voor de gebruiker, zeker wanneer er in een donkere omgeving wordt gespeeld. Dit kan ervoor zorgen dat de gebruiker sneller vermoeide ogen krijgt of zelfs hoofdpijn ervaart tijdens het oefenen.<br>
Daarnaast moeten we er rekening mee houden dat niet iedereen op hetzelfde moment van de dag gitaar zal spelen. Sommige gebruikers zullen voornamelijk overdag oefenen, wanneer er veel omgevingslicht aanwezig is. Anderen zullen eerder 's avonds spelen, wanneer de omgeving al een stuk donkerder is. De leds moeten daarom in beide situaties voldoende zichtbaar blijven, zonder dat ze te fel worden en het speelcomfort verminderen. Voor de volgende ontwikkelingsstappen kunnen we daarom onderzoeken of het mogelijk is om de **lichtsterkte van de leds aanpasbaar** te maken. Op die manier kan de gebruiker zelf bepalen hoe fel de leds branden. Zo kunnen we ervoor zorgen dat de leds in verschillende omstandigheden goed zichtbaar blijven en tegelijkertijd een aangename gebruikerservaring bieden.


<div align="center"> 
  <img src="../img/Ledjes in gitaar zijkant.jpg" width="200">
  <img src="../img/Ledjes in gitaar zijkant 2.jpg" width="200">
</div> 
Op de bovenstaande afbeelding wordt de zichtbaarheid van de leds zonder afschuining weergegeven. De leds zijn hierbij een stuk minder zichtbaar dan wanneer er een afschuining aanwezig is. Hoewel de leds duidelijk zichtbaar zijn, hangt dit sterk af van de positie waarin de gitaar wordt gehouden. Wanneer de gitaar iets schuiner wordt gehouden, zijn de leds beter zichtbaar, zoals eerder vermeld in wave 1. 

<div align="center">
  <img src="../img/Afschuining ledjes effen bovenkant.jpg" height="200">
  <img src="../img/Afschuining ledjes effen zijkant.jpg" height="200">
</div>
Op de bovenstaande afbeelding zijn alle leds in dezelfde kleur weergegeven. Hierdoor is het moeilijker om de afzonderlijke leds van elkaar te onderscheiden wanneer je de gitaar vanuit de zijkant bekijkt. Dit is een belangrijk aandachtspunt om mee te nemen in de volgende ontwikkelingsfases. We moeten er namelijk voor zorgen dat de leds visueel voldoende van elkaar gescheiden blijven en niet in elkaar overvloeien, waardoor het moeilijk wordt om te herkennen welke led bij welke snaar hoort. Daarom is het belangrijk om voldoende contrasterende kleuren te kiezen voor de leds die naast elkaar geplaatst worden. Op die manier kan de gebruiker duidelijk het onderscheid maken tussen de verschillende snaren en weet hij of zij meteen waar de vingers geplaatst moeten worden. Wanneer de gekozen kleuren te veel op elkaar lijken of onvoldoende van elkaar te onderscheiden zijn, kan dit voor verwarring zorgen bij de gebruiker. 

# CONCLUSIE
Uit deze wave hebben we besloten om verder te werken met een ledstrip die onderaan het vakje geplaatst wordt. Door de ledstrip onderaan het vakje te plaatsen, wordt de gebruiker intuïtief aangemoedigd om zijn of haar vingers op de juiste positie te plaatsen. Dit zorgt ervoor dat de gebruiker minder moet nadenken over waar de vingers precies moeten komen en zich meer kan concentreren op het correct spelen van de akkoorden. Daarnaast heeft het gebruik van een ledstrip verschillende technische voordelen. Zo zijn de ledjes al met elkaar verbonden, waardoor er minder afzonderlijke bedrading nodig is. Dit maakt het eenvoudiger om de elektronica in de gitaar te integreren en zorgt ervoor dat er minder losse verbindingen nodig zijn. Hierdoor lijkt dit de meest geschikte oplossing om verder te ontwikkelen. In verdere ontwikkeling moet rekening gehouden worden met dat de leds van lichtsterkte aanpasbaar moeten zijn en verschillende kleuren moeten kunnen aannemen.
