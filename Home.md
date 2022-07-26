Deze naslagpagina's beschrijven de functionaliteiten uit deze Home Assistant-configuratie zoals ze op dit moment worden gebruikt. De inhoud en werking is aan verandering onderhevig, en is bedoeld om de logica van het systeem te beschrijven.

## Inhoudsopgave
1. [Algemeen](#algemeen)
2. [Verlichting](#verlichting)
3. [Klimaat](#klimaat)

## Algemeen
Het doel van het automatiseren van een huis is het laten functioneren naar onze wensen, waarbij zo min mogelijk gebruikersinput nodig is. Dat wil zeggen _geen_ remote controlling, maar uitsluitend automatiseren. Daarbovenop komt dat de automatiseringen en scripts vanuit gebruiksgemak generiek zijn opgesteld: er is bijvoorbeeld slechts 1 automatisering die iedere kamer gebruikt om de verlichting aan te zetten.

In eerste instantie is het doel om de verlichting automatisch te schakelen. Nadat dit gestroomlijnd werkte is de klimaatbeheersing geautomatiseerd. De secties hieronder beschrijven globaal de werking, de benodigde helpers om iedere kamer te automatiseren.

## Verlichting
Wanneer een kamer verlicht dient te worden, hoort het huis hierop automatisch te reageren. Als de noodzaak tot verlichting niet meer aanwezig is, dan kan verlichting worden uitgeschakeld. De voorwaarden hiervoor staan hieronder:

Verlichting is nodig wanneer is voldaan aan de volgende voorwaarden:
* Er is een persoon aanwezig in de ruimte
* Er is onvoldoende natuurlijk daglicht
* Er zijn geen speciale omstandheden waardoor aanwezigheidsdetectie ongewenst is (zoals slapende mensen in een slaapkamer, of als er niemand thuis is)

Wanneer aan één van bovenstaande voorwaarde _niet_ wordt voldaan, dan is verlichting niet noodzakelijk (of wordt verlichting weer uitgeschakeld)

Verlichting in ruimtes is afhankelijk van een aantal variabelen: zo kan het zijn dat er een of meerdere lampen zijn. Deze wil je afhankelijk van de ruimte in een bepaalde standaard _scene_ laten schakelen. Daarnaast kan het ook zijn dat er af en toe speciale omstandigheden zijn waardoor er een alternatieve scene gewenst is.



### Schematisch
(Schematische weergave toevoegen)

### Helpers


###

## Klimaat