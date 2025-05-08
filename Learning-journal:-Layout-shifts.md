16-04-2025
# Cumulative Layout Shift (CLS):
## Layout shifts en de impact op de gebruikerservaring

***

## Wat is CLS?

CLS staat voor Cumulative Layout Shift, en het is een belangrijke metric binnen de Web Core Vitals, een set prestatie indicatoren van Google die meten hoe gebruikers een website ervaren. CLS meet in feite hoe stabiel de visuele layout van een pagina is tijdens het laden. Het kijkt dus niet naar hoe snel iets laadt, maar naar wat er gebeurt terwijl dingen aan het laden zijn.

Een veelvoorkomende frustratie op websites is dat tekst, knoppen of afbeeldingen ineens verschuiven terwijl je net ergens op wilde klikken. Dat is het gevolg van een Layout shift. En hoe vaak en hoe heftig zulke verschuivingen plaatsvinden tijdens het laden van een pagina, is precies wat CLS meet.



***

## Waarom is CLS belangrijk voor gebruikers?

Voor een gebruiker draait alles om vertrouwen en controle. Als je op een pagina bent en dingen verspringen zonder waarschuwing, voelt dat alsof je d controle verliest. Vooral op mobiele apparaten, waar het scherm klein is. Zo'n verschuiving kan ertoe leiden dat je op iets klikt dat je helemaal niet wilde.

Dat kan frustratie oproepen. Denk aan gebruikers die afhaken, producten die niet verkocht worden, of erger; mensen die het idee krijgen dat je website onbetrouwbaar is. Ook voor toegankelijkheid is het erg nadelig. Gebruikers die afhankelijk zijn van screenreaders of langzaam internet, worden extra hard getroffen door onvoorspelbaar gedrag van de interface.

***

## Hoe wordt CLS precies gemeten?

CLS meet het totaal van alle afzonderlijke layout shifts die plaatsvinden zonder dat de gebruiker een interactie heeft uitgevoerd. Daarbij wordt er gekeken naar twee dingen:

1. De impact van de verschuiving: hoeveel ruimte het element inneemt en hoeveel het verschuift.

2. De afstand van de verschuiving: hoe ver het element beweegt in verhouding tot de viewport.

Deze twee factoren worden vermenigvuldigd en vormen samen de 'impact score'. Alle scores bij elkaar vormen de uiteindelijke CLS score. Hoe hoger de score, hoe slechter je layout is qua stabiliteit.

***

## Wat is progressive rendering en waarom speelt dit mee?

Progressive rendering is een techniek waarbij een webpagina stap voor stap zichtbaar wordt, in plaats van alles in één keer weer te geven zodra het geladen is. Dit verhoogt dan ook gelijk de waargenomen snelheid van je site.

Maar, als je elementen tijdens deze fases toevoegt zonder daar vooraf ruimte voor te reserveren, dan kunnen die nieuwe elementen andere onderdelen van je pagina opzij of naar beneden duwen. En dat is precies wat zorgt voor layout shifts.

Stel je voor dat je bovenaan je pagina een afbeelding laat binnenkomen met JS, maar geen hoogte hebt opgegeven. Dan weet de browser niet dat daar iets komt, dus hij laat de rest van de content alvast zien. Zodra de afbeelding binnenkomt, duwt die de tekst naar beneden. Dat is een klassieke layout shift door slechte progressive rendering.

Daarom moet je bij progressive rendering altijd rekening houden met ruimtebeheer. Reserveer de plek die een afbeelding gaat innemen al voordat deze daadwerkelijk zichtbaar wordt. Zo blijft de layout stabiel, zelfs als content pas later wordt ingeladen.


***

## Wat zijn veelvoorkomende oorzaken van layout shifts?

### Afbeeldingen zonder vaste afmetingen
Dit is een van de meest voorkomende fouten. Als je een img element op je pagina zet zonder de breedte (width) en hoogte (height) te specificeren, dan weet de browser niet hoeveel ruimte hij moet vrijhouden. Hij laadt de rest van de pagina alvast in, en zodra de afbeelding verschijnt, schuift alles naar beneden om plaats te maken.

De oplossing? Geef je afbeeldingen altijd vaste afmetingen mee in HTML, of gebruik de CSS eigenschap aspect-ratio als je flexibeler wilt zijn. Hiermee geef je de browser een richtlijn voor de verhoudingen die hij moet reserveren.

### Responsive images

Ook bij gebruik van srcset of picture kan dit misgaan. Die zorgen ervoor dat verschillende formaten afbeeldingen worden ingeladen, afhankelijk van de schermgrootte of resolutie. Als je daarbij niet zorgt voor consistente verhoudingen of geen ruimte reserveert, dan kan de gekozen afbeelding alsnog voor een layout shift zorgen zodra hij geladen wordt.


***

### Wat betekent "ruimte reserveren" en wat is aspect ratio?

Ruimte reserveren betekent dat je de browser vertelt: "hier komt iets, houd daar alvast ruimte voor vrij".

Dat doe je bijvoorbeeld door width en height toe te voegen aan img tags. Of door in CSS min-height te gebruiken. Nieuw is ook de eigenschap aspect ratio. Hiermee kun je aangeven in welke verhouding een element getoondmoet worden, zonder dat je per se een vaste hoogte hoeft te definieren.