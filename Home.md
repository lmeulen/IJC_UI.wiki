# Korte handleiding
![Hoofdscherm]( https://github.com/lmeulen/IJC_UI/blob/master/IJC_UI/Screenshots/Uitslag%20compleet.jpg )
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
![](https://github.com/lmeulen/IJC_UI/blob/master/IJC_UI/Screenshots/Start.jpg)
Groepen (A), Wedstrijdgroepen (B) en Wedstrijden (C)

### Workflow
- Begin met het systeem in automatische modus
- Leg voor elke speler in elke groep de aanwezigheid vast. Dit kan door op het vinkje in de eerste kolom van de linkertabel te klikken. Door op de header van deze kolom te klikken, worden all spelers aanwezig of afwezig gemeld.
- Het programma heeft nu automatisch alle wedstrijdgroepen en wedstrijden ingedeeld. 
- Zet automatisch uit (knop linksboven gelabeled met 'Auto')
- Met de knop 'Export' wordt er een Excel bestand gemaakt met daarin alle wedstrijden. Dit bestand wordt automatisch geopend in OpenOffice of Word. Deze kan geprint worden en per speellokaal verdeeld worden. Deze stap zet het systeem ook vanzelf op niet-automatisch!
- Aan het eind van de speelavond komen alle lijsten retour met de uitslagen
- Uitslagen kunnen worden ingevuld na klikken op '3a. Uitslagen'
- Uitslagen worden verkort ingevuld met een '1' voor wit wint, '0' voor zwart wint en '2' voor gelijkspel. Er wordt automatisch overgestapt naar de volgende wedstrijd na invullen uitslag. Door deze invoerwijze hoeft alleen de kolom met uitslagen van wit afgelezen te worden.
- Indien één uitslag verkeerd is ingevuld, kan deze gecorrigeerd worden in de rechter tabel in de meest rechtse kolom. Hierin kan een nieuwe waarde worden ingevuld op de wijze zoals hierboven vermeld.
- Als extern gespeekde wedstrijden mee spelen, kunnen de spelers die extern hebben gespeeld opgegeven worden na keuze voor '3b. Extern'. In dit scherm kan in ieder veld de naam (of 2 letter afkorting) van de betreffende spelers worden ingevuld.
- Als alle uitslagen zijn ingevuld, kan de nieuwe stand berekend worden met '4. Update stand'. Er wordt een nieuwe stand gegenereerd en een aantal bestanden gegenereerd. De nieuwe stand wordt ook getoond in een popup scherm.

### Afwijkingen
Helaas loopt er wel eens wat anders. Hieronder is voor een aantal van deze situaties beschreven hoe te handelen. Zodra er éénmaal wedstrijdschema's zijn gemaakt, moet altijd de mode automatisch op UIT staan.

#### Speler te laat aanwezig (speelt in eigen groep)
- Meld de speler aanwezig in de linker tabel.
- Druk op '1a. Maak wedstrijdgroep'. De getoonde wedstrijdgroep wordt bijgewerkt en de nieuwe speler wordt togevoegd. Er verandert niets aan de doorshuivers naar een hogere groep en de doorschuivers die uit een lagere groep aan deze groep zijn toegevoegd. Het voorkomen van een trio werkt hierbij dus niet meer.
- Druk op '1b. Maak speelschema'. Alleen het wedstrijdschema voor deze groep wordt bijgewerkt. Alle andere wedstrijdgroepen en wedstrijdschema's zijn overanderd.
- Exporteer het schema opnieuw en print alleen de pagina van deze groep.

#### Speler te laat aanwezig (speelt in hogere groep)
- Meld de speler aanwezig in de linker tabel.
- Druk op '1a. Maak wedstrijdgroep'. De getoonde wedstrijdgroep wordt bijgewerkt en de nieuwe speler wordt togevoegd. Er verandert niets aan de doorshuivers naar een hogere groep en de doorschuivers die uit een lagere groep aan deze groep zijn toegevoegd. Het voorkomen van een trio werkt hierbij dus niet meer.
- Klik met de rechtermuisknop op de nieuw toegevoegde speler in de middelste kolom en kies 'Doorschuiven naar hogere groep'.
- Wissel tabblad naar de hogere groep en vervolg de stappen zoals hierboven weergegeven.

#### Andere wedstrijd gespeeld
- Open voor de betreffende groep het speelschema beheerscherm '1c. Bewerk speelschema'
- In dit scherm kunnen wedstrijden aangepast en toegevoegd worden. Er is een contectmenu onder de rechtermuisknop en het is mogelijk spelers te slepen vanuit de spelerlijst naar de wedstrijdlijsten.

#### Speler toch niet aanwezig
- Volg dezelfde stappen alsof een speler alsnog aanwezig is alleen dan met het afmelden van een speler.
- Indien deze speler in een hogere groep speelt, kan deze verwijderd worden vanuit het contectmenu achter de spelernaam in de middelste tabel.

#### Speler toch niet aanwezig, reglementair verloren
- Indien te laat opgemerkt dat een speler niet aanwezig is, verliest hij regelementair biede wedstrijden. Zijn potentiele tegenstanders moeten deze winstpunten wel krijgen, aangezien zij niet de dupe mogen worden van de afwezigheid van een ander.
- Vul de wedstrijden in als gewonnen door de wel aanwezige speler. Door resultaten nu te verwerken, krijgen zijn tegenstanders de winstpunten en verliest de afwezige speler.
- Indien er een goede reden is, om de afwezig reglementair afwezig te melden, meld hem dan aanwezig in de linker tabel en laat de wedstrijden staan, gewonnen door de tegenstanders. Als nu de stand bijgewerkt wordt, krijgen zijn tegenstanders de winstpunten maar wordt de afwezige speler afwezig gemeld en krijgt hier de regelementaire punten voor indien dit zijn eerste afwezigheid in een periode betreft.