# Korte handleiding

### Opstarten
Bij het opstarten van het programma wordt er gekeken of er input gegevens beschikbaar zijn.
* **status.json** Dit is een statusbestand dat automatisch door IJC_UI wordt gemaakt bij afsluiten
* **uitslag.txt** Een export bestand van IJC_UI, of andere indelingsprogramma waarmee verder gewerkt kan worden

### Datastructuur
De data is opgedeeld in 4 delen:
+ Groepen - Spelers zijn verdeeld over meerdere groepen die onderling een competitie spelen (linkerkolom in het hoofdscherm)
+ Wedstrijdgroepen - Op basis van aanwezigheid worden er wedstrijdgroepen samengesteld. Hierbij schuiven soms ook spelers door naar een hogere groep (middelste kolom in het hoofdscherm)
+ Wedstrijden - Voor iedere wedstrijdgroepen worden de wedstrijden voor een ronde opgesteld. Meestal worden er twee wedstrijden per speler per ronde gespeeld (rechterkolom in het hoofdscherm
+ Nieuwe groepen - Na het verwerken van de resultaten staan hierin de nieuwe groepsstanden

### Workflow
- Begin met het systeem in automatische modus
- Leg voor elke speler in elke groep de aanwezigheid vast. Dit kan door op het vinkje in de eerste kolom van de linkertabel te klikken. Door op de header van deze kolom te klikken, worden all spelers aanwezig of afwezig gemeld.
- Het programma heeft nu automatisch alle wedstrijdgroepen en wedstrijden ingedeeld. 
- Zet automatisch uit (knop linksboven gelabeled met 'Automatisch'
- Met de knop 'Export' wordt er een Excel bestand gemaakt met daarin alle wedstrijden. Dit bestand wordt automatisch geopend in OpenOffice of Word. Deze kan geprint worden en per speellokaal verdeeld worden.
- Aan het eind van de speelavond komen alle lijsten retour met de uitslagen
- Uitslagen kunnen worden ingevuld na klikken op '3a. Uitslagen'
- Uitslagen worden verkort ingevuld met een '1' voor wit wint, '0' voor zwart wint en '2' voor gelijkspel. Er wordt automatisch overgestapt naar de volgende wedstrijd na invullen uitslag. Door deze invoerwijze hoeft alleen de kolom met uitslagen van wit afgelezen te worden.
- Indien één uitslag verkeerd is ingevuld, kan deze gecorrigeerd worden in de rechter tabel in de meest rechtse kolom. Hierin kan een nieuwe waarde worden ingevuld op de wijze zoals hierboven vermeld.
- Als extern gespeekde wedstrijden mee spelen, kunnen de spelers die extern hebben gespeeld opgegeven worden na keuze voor '3b. Extern'. In dit scherm kan in ieder veld de naam (of 2 letter afkorting) van de betreffende spelers worden ingevuld.
- Als alle uitslagen zijn ingevuld, kan de nieuwe stand berekend worden met '4. Update stand'. Er wordt een nieuwe stand gegenereerd en een aantal bestanden gegenereerd. De nieuwe stand wordt ook getoond in een popup scherm.

### Afwijkingen
Helaas loopt er wel eens wat anders. Hieronder is voor een aantal van deze situaties beschreven hoe te handelen. Zodra er éénmaal wedstrijdschema's zijn gemaakt, moet altijd de mode automatisch op UIT staan.
#### Speler te laat aanwezig

