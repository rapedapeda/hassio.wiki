In de basis gaat het er bij de zonwering om dat de zon niet het huis kan betreden wanneer extra warmte ongewenst is. Gemakshalve is dat tijdens de zomermaanden, wanneer de binnentemperatuur zonder te verwarmen al warmer is dan circa 21 graden, en de zon voldoende kracht heeft.

# Hardware
Het huis heeft 2 type zonwering:
* Zonnescherm (awning) op de begane grond aan de achterkant
* Rolluik voor en achter op de eerste etage
* Rolluik voor en achter op de tweede etage

Slechts één van de drie rolluiken (voorkant, 1e) is uitgerust met een elektrische motor (en een Shelly 2.5), het zonnescherm is ook uitgerust met een Shelly 2.5. 

# Uitgangspunten
In principe werkt de zonwering automatisch (mode: auto), waarbij het afhankelijk van omgevingsparameters de zonwering op tijd laat openen en sluiten. Ook is er een handmatige mode voor het geval we zelf iets anders wensen. Het idee komt voor uit de werking van bijvoorbeeld _climate_ en _fan_ entiteiten.

De volgende omgevingsfactoren worden (vooralsnog, ik schrijf dit in de zomer) meegenomen:
* Stand van de zon (horizontaal)
* Kracht van de zon
* Binnentemperatuur
* Buitentemperatuur (max)
* Weersconditie (buienradar en knmi)
* Regenvoorspelling

(N.B. Het is de bedoeling om met een fatsoenlijk weerstation de weerscondities beter te kunnen meten, Buienradar en het KNMI hebben nogal eens andere opvatting over 'bewolking' of regen dan ik :)) 

# Entiteiten en helpers
Per groep/zone heb ik de volgende hepers en entiteiten:
* input_select.zonwering_modus_zonnescherm (auto, handmatig)
* automatisering voor het openen
* automatisering voor het sluiten op basis van de zonstand
* automatisering voor het sluiten bij slecht weer

(N.B. Handmatige modus moet in de toekomst automatisch geactiveerd worden als we de fysieke knop op de muur gebruiken, of via HomeKit commando's geven)
