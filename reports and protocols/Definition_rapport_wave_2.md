# WAVE 2
## INTRODUCTIE

Tijdens wave 1 werden drie verschillende manieren van feedback getest: ledjes in de gitaar, een externe add-on en handschoenen met sensoren. Uit de gebruikerstesten bleek dat de ledjes in de gitaar de meest geschikte oplossing waren. Daarom werd besloten om hiermee verder te werken. In wave 2 bouwen we voort op deze keuze door verschillende plaatsingen en uitvoeringen van de ledjes te testen. Hierbij onderzoeken we vooral hoe de ledjes zo zichtbaar mogelijk gemaakt kunnen worden en hoe ze het best in de gitaar geïntegreerd kunnen worden, zonder het speelcomfort te beïnvloeden.

Uitgebreidere informatie over wave 1 kan u hier vinden: [rapport wave 1](Definition_rapport_wave_1.md) 

## ONDERZOEKSVRAAG
Bij Wave 2 zijn we verdergegaan met de meest veelbelovende methode uit Wave 1. Hierop hebben we verschillende iteraties gemaakt om te onderzoeken welke methode het beste werkt om de leds in de gitaar te verwerken. Hierbij staat de onderzoeksvraag: "Op welke manier kunnen de ledjes worden geplaatst in of aan de gitaar, dat het zicht voor de speler duidelijk is?" centraal.

## ONDERZOEKSMETHODE
Tijdens wave 2 hebben we opnieuw gebruikerstesten uitgevoerd bij personen die tot onze vooropgestelde doelgroep behoren. Hierbij werden de verschillende iteraties van de ledjes getest om te bepalen welke plaatsing en vormgeving het meest geschikt zijn tijdens het gitaarspelen. Op basis van hun ervaringen en feedback konden we de zichtbaarheid, het gebruiksgemak en de positionering van de ledjes verder evalueren en bepalen met welke oplossing we het best verder konden gaan.

Meer informatie over de uitgevoerde testen is hier terug te vinden: [Intervieuwprotocol wave 2](Definition_protocol_intervieuws-wave2.md) 




## IDEEGENERATIE
Tijdens deze wave hebben we vooral onderzocht hoe we de leds het best in de gitaar kunnen integreren. Hierbij lag de nadruk op het vinden van de meest geschikte plaatsing, zodat de leds tijdens het gitaarspelen goed zichtbaar zijn voor de gebruiker.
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
Losse leds bieden als voornaamste voordeel dat je ze direct op de exacte positie in elk vakje kunt plaatsen, wat handig is omdat de vakjes op een gitaarhals steeds smaller worden en dat ronde leds netter in boorgaatjes passen. In de praktijk weegt dit echter niet op tegen het enorme aantal draden dat hiervoor nodig is.

Een ledstrip biedt daarom een veel praktischer alternatief. Omdat de leds al onderling met elkaar verbonden zijn, neemt het geheel aanzienlijk minder ruimte in voor bedrading en bespaart het veel montagetijd. Hoewel de strip mogelijk op maat geknipt moet worden om de krimpende fret-afstanden te volgen, bleek deze optie voor het prototype veruit het meest haalbaar. 
Met een Digitale LED printplaat kunnen alle 8 leds afzonderlijk qua kleur en helderheid kunt aangestuurd worden via slechts één enkele datapin (DIN) van een microcontroller zoals een Arduino, ESP32 of Raspberry Pi. Dit komt omdat elke WS2812B-led een eigen ingebouwde aansturingschip heeft. Deze oplossing is dus ideaal omdat het alle nodige voordelen bezit: de leds kunnen apart worden aangestuurd met maar 1 pin, dus er zijn minder draden nodig. En daarnaast kan het verschillende kleuren aannemen, omdat het RGB leds zijn (rood-groen-blauw en combinaties). Er is nog niet verder gekeken naar hoe het aangesloten moet worden, omdat dit onder elektronica valt, maar er zal hier in het 2de semester verder naar gekeken worden.


### 2. Positie van de lichtjes

Met dit prototype was het belangrijk om te onderzoeken hoe de positie van de leds de vingerplaatsing van de gebruiker beïnvloedt. Voor een zuivere klank zonder rammelende snaren (fret buzz) moet je tijdens het gitaarspelen je vinger zo dicht mogelijk tegen het onderste fretdraadje plaatsen, zonder erop te drukken. We wilden daarom testen welke positie in het vakje het meest intuïtief werkt en de juiste speeltechniek stimuleert. 
Onderaan (net voor het fretdraadje): De speler plaatst zijn vinger direct op de juiste plek, maar dekt het lampje wel af zodra de snaar wordt ingedrukt. 
In het midden: Dit sluit aan bij traditionele positiestippen en biedt een goed compromis tussen zichtbaarheid en oriëntatie, al kan het beginners verleiden hun vinger te ver van het fretdraadje te zetten. 
Bovenaan (net na het vorige fretdraadje): Het lampje blijft tijdens het spelen maximaal zichtbaar, maar het risico bestaat dat de speler zijn vinger onbewust te hoog in het vakje plaatst, wat een slechtere klank oplevert.
<div align="center">
  <img src="../img/uitholling felle ledjes bovenkant.jpg" height="200">
  <img src="../img/uitholling felle ledjes zijkant.jpg" height="200">
  <img src="../img/uitholling zachte ledjes bovenkant.jpg" height="200">
  <img src="..//img/uitholling zachte ledjes zijkant.jpg" height="200">
</div>
Om de zichtbaarheid te verhogen hebben we ook gekeken naar hoe we de nek van de gitaar kunnen aanpassen om de zichtbaarheid van de ledjes te verbeteren. Hiervoor hebben we een afschuining gemaakt hierdoor kan je elk ledje op een duidelijke manier zien. 
<div align="center">
  <img src="../img/Ledjes in gitaar zijkant.jpg" height="200">
  <img src="../img/Ledjes in gitaar zijkant 2.jpg" height="200">
</div>
Dit is de zichtbaar heid zonder de afschuining. Wel zichtbaar maar je moet de gitaar schuin houden. Dit doen beginners. 
<div align="center">
  <img src="../img/Afschuining ledjes effen bovenkant.jpg" height="200">
  <img src="../img/Afschuining ledjes effen zijkant.jpg" height="200">
</div>
Ook belangrijk om te kijken naar de kleur van de ledjes, niet elke kleur is even fel waardoor dus ook niet even zichtbaar. Ook kijken naar verschillende kleuren anders blenden de ledjes in met elkaar en zie je niet meer goed waar je precies je vinger moet plaatsen.

# CONCLUSIE
Uit deze wave hebben we besloten om verder te werken met een ledstrip die onderaan de fret geplaatst wordt. Door de ledstrip onderaan de fret te plaatsen, wordt de gebruiker intuïtief aangemoedigd om zijn of haar vingers op de juiste positie te plaatsen. Dit zorgt ervoor dat de gebruiker minder moet nadenken over waar de vingers precies moeten komen en zich meer kan concentreren op het correct spelen van de akkoorden. Daarnaast heeft het gebruik van een ledstrip verschillende technische voordelen. Zo zijn de ledjes al met elkaar verbonden, waardoor er minder afzonderlijke bedrading nodig is. Dit maakt het eenvoudiger om de elektronica in de gitaar te integreren en zorgt ervoor dat er minder losse verbindingen nodig zijn. Hierdoor lijkt dit de meest geschikte oplossing om verder te ontwikkelen.
