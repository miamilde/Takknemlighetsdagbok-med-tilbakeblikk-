SMÅ GLEDER – PWA-PAKKE

Dette er en installérbar nettapp (PWA) for iPhone og andre enheter.

VIKTIG:
- Denne mappen må først publiseres på en HTTPS-nettadresse. PWA-installasjon og offline-støtte krever HTTPS (localhost er unntaket).
- Pakken i seg selv er ikke publisert på internett, og den har derfor ingen installasjonsadresse ennå.
- Dagboken lagres lokalt i nettleseren på enheten. Den synkroniseres ikke automatisk mellom enheter og er ikke kryptert.
- Bruk Eksporter sikkerhetskopi jevnlig, og oppbevar filen privat.
- Hvis nettleserdata slettes, kan lokale innlegg forsvinne uten sikkerhetskopi.

SLIK LEGGER DU DEN PÅ IPHONE NÅR DEN ER PUBLISERT:
1. Åpne nettadressen i Safari.
2. Trykk Del-knappen.
3. Velg «Legg til på Hjem-skjerm».
4. Trykk «Legg til».

FILER:
- index.html: selve appen
- manifest.webmanifest: appnavn, ikon og installasjonsinnstillinger
- sw.js: enkel offline-cache
- icon-192.png og icon-512.png: appikoner

For publisering må alle filene i denne mappen lastes opp til en statisk HTTPS-hostingtjeneste. Ingen backend eller konto er bygget inn i denne versjonen.
