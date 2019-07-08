# Innledning
Programmet KL-mast brukes for å
* beregne krefter i topp av fundament for kontaktledningsmast med utligger.
* dimensjonere kontaktledningsmast med utligger. 

Følgende master beregnes og kontrolleres:
* Gittermaster type B (B2, B3, B4, B6) og H (H3, H5, H6)
* Bjelkemaster type HEB (HE200B, HE220B, HE240B, HE260B, HE280B) samt HE260M

Programmet beregner normalkraft (N), skjærkraft (V), bøyemoment (M) og torsjonsmoment (T) i fundamenttopp samt forskyvning av kontakttråd og torsjonsvinkel i kontakttrådhøyde.

Kreftene beregnes som funksjon av kurveradius, masteavstand, type mastefelt (linjemast med enkel utligger, linjemast med dobbel utligger eller siste seksjonsmast før avspenning), mastefunksjoner (avspenningsmast osv.), strekk- eller trykkutligger, om mastene skifter side av sporet og hva som henger i masta.

## Nødvendig programvare

For å kjøre programmet kreves en Python-distribusjon installert på maskina, fortrinnsvis versjon 3.0 eller nyere. Videre kreves tilgang til modulene numpy og scipy.

## Laster

Programmet regner med laster som egenvekt (inkl. strekk i loddavspente ledninger), snø- og islast, vindlast og temperaturlast (som gir strekk i fastavspente ledninger). Differansestrekk i fastavspente ledninger beregnes dynamisk basert på geometri og klimatiske forhold. Montasjelast medtas ikke, da snø/is og vindlaster vanligvis dekker montasjelast slik at det ikke er nødvendig å regne med disse lastene.

## Forutsetninger
Uttrykket «neste mast» betyr påfølgende mast i sporets lengderetning.
Følgende forutsetninger ligger til grunn for programmet:

* Programmet regner krefter i topp av fundament for utliggermaster og kan ikke uten videre brukes for åkmaster.
* Avstanden fra senter mast til senter spor (SMS) er den samme for den beregnede mast og for neste mast.
* Samme mastedata og samme spordata (kurveradius, overhøyde, sikksakk) gjelder for forrige/neste mast som for beregnet mast. Eneste mulige forskjell er at neste mast kan stå på motsatt side av sporet samt forrige/neste mast kan ha varierende høyde.
* Fixpunktmasta og de to fixavspenningsmastene må stå på samme side av sporet. 
* Programmet kan ikke brukes for å beregne ei mast dersom neste mast i begge retninger står på andre side av sporet. 
* Avspenningsbardun for avspenningsmast og fixavspenningsmast festes parallelt kraften den barduneres opp mot i horisontalplanet og har en vinkel på 40° ned mot bakken.
* Programmet bygger antar at fastavspente ledninger gjøres helt faste til masta. I praksis vil det være noe fleksibilitet i systemet som gjør at virkelige krefter fra fastavspente ledninger vil være noe mindre enn det programmet viser.
* Fastavspente ledninger monteres ved 5 °C med initialstrekk hentet fra tabulerte verdier for oppspenningskraft.
* Det forutsettes at avstand fra loddavspenning til fixpunkt i begge retninger er like lang. Dette kommer til anvendelse ved torsjonsberegning for linjemast m/dobbel utligger og for siste seksjonsmast før avspenning.

# Inngangsdata

Bare ledninger som er tegnet med rødt (heltrukken linje) inngår i beregninger av aktuell mast. Ledninger med blå farge (stiplet) er vist for å gi bedre oversikt.

## Mastefelt
### Linjemast med enkel utligger
### Linjemast med dobbel utligger
### Siste seksjonsmast før avspenning
## Mastefunksjoner
### Fixpunktmast
### Fixavspenningsmast
### Avspenningsmast
### Master bytter side
### Strekkutligger
### Trykkutligger
## Fastavspente ledninger
### Mate- / fjernledning
### AT-ledning
### Jordledning
### Forbigangsledning / fiberoptisk ledning
### Returledning
## System
### Radius
### Vindutsatt strekning (høyfjell)
### Masteavstand
## Klima
### Geometriske data
### Avhengigheter
## Master
### Stålkvalitet
### Avstand fra aktuell mast til fixpunkt
## Avansert
### Beregningsprosedyre
### Materialkoeffisient
### Traverslengde
### Avspenningsbardun
### Differansestrekk
### Ledningers midlere innfestingshøyde
### Egendefinert last og vindfang
# Resultater
## Grensetilstander
## Bruddgrense
## Bruksgrense for forskyvning av KL
## Bruksgrense totale forskyvninger
## Tolkning av resultater
# Teori / informasjon
## Ledninger
### System 20A
### System 20B
### System 25
### System 35
### Fastavspente ledninger
# Laster
## Lastsituasjoner og lastfaktorer
## Vertikale laster

