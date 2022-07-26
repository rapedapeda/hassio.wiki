Deze naslagpagina's beschrijven de functionaliteiten uit deze Home Assistant-configuratie zoals ze op dit moment worden gebruikt. De inhoud en werking is aan verandering onderhevig, en is bedoeld om de logica van het systeem te beschrijven.

# Inhoudsopgave
1. [Algemeen](#algemeen)
2. [Verlichting](#verlichting)
3. [Klimaat](#klimaat)

# Algemeen
Het doel van het automatiseren van een huis is het laten functioneren naar onze wensen, waarbij zo min mogelijk gebruikersinput nodig is. Dat wil zeggen _geen_ remote controlling, maar uitsluitend automatiseren. Daarbovenop komt dat de automatiseringen en scripts vanuit gebruiksgemak generiek zijn opgesteld: er is bijvoorbeeld slechts 1 automatisering die iedere kamer gebruikt om de verlichting aan te zetten.

In eerste instantie is het doel om de verlichting automatisch te schakelen. Nadat dit gestroomlijnd werkte is de klimaatbeheersing geautomatiseerd. De secties hieronder beschrijven globaal de werking, de benodigde helpers om iedere kamer te automatiseren.

# Verlichting
Wanneer een kamer verlicht dient te worden, hoort het huis hierop automatisch te reageren. Als de noodzaak tot verlichting niet meer aanwezig is, dan kan verlichting worden uitgeschakeld. De voorwaarden hiervoor staan hieronder:

Verlichting is nodig wanneer is voldaan aan de volgende voorwaarden:
* Er is een persoon aanwezig in de ruimte
* Er is onvoldoende natuurlijk daglicht
* Er zijn geen speciale omstandheden waardoor aanwezigheidsdetectie ongewenst is (zoals slapende mensen in een slaapkamer, of als er niemand thuis is)

Wanneer aan één van bovenstaande voorwaarde _niet_ wordt voldaan, dan is verlichting niet noodzakelijk (of wordt verlichting weer uitgeschakeld)

Verlichting in ruimtes is afhankelijk van een aantal variabelen: zo kan het zijn dat er een of meerdere lampen zijn. Deze wil je afhankelijk van de ruimte in een bepaalde standaard _scene_ laten schakelen. Daarnaast kan het ook zijn dat er af en toe speciale omstandigheden zijn waardoor er een alternatieve scene gewenst is.

Er is alleen verlichting noodzakelijk als er onvoldoende natuurlijk licht is. Natuurlijk licht wordt per ruimte (op een maatgevende) locatie gemeten met een lichtsensor (Aqara of BH170). Om dit goed te kunnen finetunen is een template sensor gebruikt die de input van de lichtsensor vergelijkt met een _input_number_ helper die via de gebruikersinterface kan worden ingesteld. Als de gemeten waarde onder de drempelwaarde komt, dan is licht noodzakelijk. Een voordeel hiervan, ten opzichte van schakelen op tijd, is dat deze methode rekening houdt met het weer, of eventuele gordijnen die gesloten zijn.

De aanwezigheid van personen wordt in dit geval gedaan met binaire sensoren (PIR, microwave of mmwave), die wanneer getriggerd de aanwezigheid van personen (of huisdieren :() aantonen. Omdat een ruimte een combinatie van sensoren kan bevatten worden deze ondergebracht in een _binary sensor group_. Ik heb in mijn situatie nog geen noodzaak gevonden voor een Bayesian sensor. Niet altijd is aanwezigheid gewenst. Voor deze gevallen wordt een aparte input_boolean gebruikt die handmatig of automatisch kan worden ingeschakeld.

## Structuur
(Schematische weergave toevoegen)

De volgende _helpers_ en _sensoren_ worden per kamer gebruikt:
(vervang "kamer" voor de naam van de kamer, bijvoorbeeld "slaapkamer"; schrijf de naam aan een)

| Naam | Soort | Type | Naamgeving|
|-|-|-|-|
|Hoofdschakelaar| helper | toggle | input_boolean.verlichting_kamer |
| Daglichtsensor| helper | threshold | binary_sensor.daglicht_kamer |
| Aanwezigheidssensor | helper | group | binary_sensor.aanwezigheid_kamer |
| Scenes| scene| - | scene.kamer_normaal, scene.kamer_uit |
| Selectiebox scene per kamer| helper | dropdown | input_select.scene_kamer |
| Vertraging lampen uit| helper | timer | timer.uitschakelen_kamer |
| Vertraging| helper | number | input_number.uitschakelen_ kamer |
| Aanwezigheid overrule| helper | toggle | switch.geendetectie_kamer |

* Hoofdschakelaar: light, input_boolean.verlichting_kamer
* Daglichtsensor: threshold, binary_sensor.daglicht_kamer
* Aanwezigheidssensor: group, binary_sensor.aanwezigheid_kamer

* Scenes: scene.kamer_normaal, scene.kamer_uit
* Selectiebox scene per kamer: input_select.scene_kamer

* Vertraging lampen uit: timer.uitschakelen_kamer
* Vertraging: input_number.uitschakelen_ kamer
* Aanwezigheid overrule: switch.geendetectie_kamer


**Hoofdschakelaar**: Met deze entity wordt het licht aangedaan door de automatisering. Daarnaast kun je deze entiteit doorgeven aan je frontend/HomeKit om de verlichting handmatig te kunnen aansturen.
**Daglichtsensor**: Deze sensor checkt de huidige gemeten aantal lux in de ruimte, en vergelijkt dit met een referentiewaarde. Het is mogelijk dit via de GUI in te stellen met een 'threshold'-sensor. N.B. Wanneer je gemiddelden/max/min van meerdere sensoren wilt gebruiken kun je een 'min/max/median-sensor' maken, en deze als input voor de thresholdsensor geven.
**Aanwezigheidssensor**: Met deze group wordt bepaald of een van de bewegingssensoren getriggerd is. Via de GUI kunnen aan deze group alle relevante sensoren worden toegevoegd.

**Scenes**: Maak per kamer scenes aan die beginnen met de kamernaam (zonder spaties/underscore) gevolgd door de naam: mogelijkheden moeten overeenkomen met de input_select van hieronder.
**Selectiebox scenes**: Met deze dropdown kan de scene per kamer automatisch en handmatig worden aangepast. Wanneer de hoofdschakelaar aan gaat, zorgt een automatisatie ervoor dat de juiste scene wordt uitgelezen en wordt geactiveerd.

**Vertraging uit**: Deze timer wordt gestart als er geen aanwezigheid meer is gedetecteerd.
**Vertraging**: De tijdsduur van de timer hierboven.
**Aanwezigheid overrule**: een conditie die (wanneer 'aan') zorgt dat lampen niet worden ingeschakeld bij detectie van aanwezigheid.

***

# Automatiseringen

### Automatisering inschakelen verlichting
Wanneer is voldaan aan bovenstaande drie voorwaarden schakel dan de _huidige_ scene in (uit de input_select).

De trigger voor is een state change van _aanwezigheid_ en de _lichtstatus. Als aanwezigheid naar aan gaat, dan geldt dat de lichtstatus als conditie nog steeds wordt meegenomen. Andersom: als het donker wordt, geldt aanwezigheid nog steeds als conditie. De actie is het inschakelen van de input_boolean van de verlichting van de desbetreffende ruimte.

Wanneer de input_boolean van de verlichting is ingeschakeld (trigger) wordt de huidige scene (status input_select) geactiveerd (actie). Hiervoor is een aparte automatisering gebruikt.

### Automatisering uitschakelen verlichting
Wanneer niet meer is voldaan aan de drie voorwaarden, schakel dan de verlichting weer uit.

De trigger voor is een state change van _aanwezigheid_ en de _lichtstatus. Als aanwezigheid naar uit gaat, dan geldt dat de lichtstatus als conditie nog steeds wordt meegenomen. Andersom: als het licht wordt, geldt aanwezigheid nog steeds als conditie. De actie is het uitschakelen van de input_boolean van de verlichting van de desbetreffende ruimte.

### Automatisering scene aanpassen
Wanneer de input_select met de scene voor de kamer wijzigt (trigger), én de verlichting is aan (conditie), dan wordt de verlichting aangepast (action).

### Naamgeving
Vervang 'ruimte' hieronder in de gewenste naam van de ruimte (zonder spaties), bijvoorbeeld: woonkamer, overloopeerste.

## Klimaat