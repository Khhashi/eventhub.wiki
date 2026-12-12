# Møteplass

Møteplass hjelper deg å finne arrangementer og møte folk. Du kan lage arrangementer, melde deg på og se endringer med en gang.

**[Prøv live demoen](https://eventmeeting-f3eu.onrender.com/events)** · [Kildekode](https://github.com/Khhashi/eventhub) · [README](https://github.com/Khhashi/eventhub#readme)

## Dette kan du gjøre

- Søke etter og filtrere arrangementer.
- Se hvor arrangementene er på kartet.
- Lage og endre arrangementer med bilder og maks antall plasser.
- Melde deg på eller av. Hvis arrangementet er fullt, står du på venteliste.
- Se nye arrangementer og påmeldinger uten å laste siden på nytt.
- Logge inn med Google eller e-post og passord.

## Teknologien bak appen

| Del | Teknologi |
|---|---|
| Nettside | React, Vite, React Router |
| Server | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Innlogging | Google OAuth 2.0, JWT i en cookie JavaScript ikke kan lese |
| Kart | Leaflet, OpenStreetMap, Kartverket og Geonorge |
| Oppdateringer | Socket.IO |
| Tester og sikkerhet | Vitest, Testing Library, Supertest, GitHub Actions og CodeQL |
| Drift | Render |

## Start appen lokalt

Se [[Oppsett lokalt]] for hva du trenger og hvordan du starter appen. Du trenger Node.js 22 og MongoDB. Google OAuth trengs for å teste Google-innlogging.

## Dokumentasjon

- [[Arkitektur]] – slik delene i appen henger sammen.
- [[API og sanntid]] – hvordan nettsiden henter data fra serveren.
- [[Testing og utrulling]] – hvordan du tester og publiserer appen.
- [Detaljert API-dokumentasjon](https://github.com/Khhashi/eventhub/blob/main/docs/API.md)
- [Detaljert arkitekturdokument](https://github.com/Khhashi/eventhub/blob/main/docs/ARCHITECTURE.md)

## Sikkerhet

Serveren sjekker hvem som har tilgang. Bare arrangøren eller en admin kan endre eller slette et arrangement. Innloggingstokenet ligger i en cookie som JavaScript ikke kan lese. Serveren sjekker også data, setter nettleserregler og begrenser hvor mange forespørsler som kan sendes.

Se [sikkerhetspolicyen](https://github.com/Khhashi/eventhub/blob/main/SECURITY.md) for hvordan du melder fra om sikkerhetsfeil.