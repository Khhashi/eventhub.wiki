# Arkitektur

Møteplass er en fullstack-app. Express serverer både API-et og den bygde React-appen, mens MongoDB lagrer brukere, arrangementer og påmeldinger.

## Oversikt

~~~mermaid
flowchart LR
    Browser[React i nettleser] -->|REST /api| Express[Express API]
    Browser <-->|Socket.IO| Express
    Express -->|Mongoose| Mongo[(MongoDB)]
    Browser -->|OAuth 2.0| Google[Google]
    Browser -->|adresser og kart| Places[Kartverket / OpenStreetMap]
~~~

I lokal utvikling kjører Vite på port 5173 og API-et på port 3000. I produksjon serveres bygget fra Express.

## Backend

Forespørslene går gjennom routes, middleware og controllers før data leses eller lagres via Mongoose-modellene.

| Del | Ansvar |
|---|---|
| Routes | Kobler URL og HTTP-metode til middleware og controller |
| Middleware | Innlogging, rolle- og ID-sjekk, sikkerhetsheadere, validering og feilhåndtering |
| Controllers | Regler for arrangementer, påmelding, eierskap og svar til klienten |
| Models | Mongoose-skjemaer for brukere og arrangementer |
| Socket.IO | Verifiserer innlogging og sender endringer til tilkoblede klienter |

## Frontend

React-sidene bruker gjenbrukbare komponenter og samler API-kall i klientens API-moduler. Socket.IO-klienten følger endringer i arrangementer. Kart og adresseforslag leveres av Leaflet/OpenStreetMap og Kartverket/Geonorge.

## Data og tilgang

Et arrangement har én arrangør (createdBy) og en liste med påmeldte (attendees). Alle kan lese arrangementer. Opprettelse krever rollen organizer eller admin. Bare arrangøren eller en administrator kan redigere og slette. Påmelding og avmelding krever innlogging.

Når kapasitet er satt, gir systemet plass til de første påmeldte og lar resten stå på venteliste. Når en plass blir ledig, flyttes neste deltaker opp.

## Innlogging og sikkerhet

- Google OAuth og e-post/passord støttes.
- Passord hashes før lagring. JWT brukes for innloggede forespørsler og lagres i httpOnly-cookie i nettleseren.
- Serveren validerer data og bilder, begrenser forespørsler og setter sikkerhetsheadere.
- Bruker- og arrangementsdata autoriseres på serveren; skjuling av knapper i klienten er ikke nok.
- Hemmeligheter ligger i miljøvariabler, ikke i repoet.

## Les videre

- [Detaljert arkitektur og diagrammer i repoet](https://github.com/Khhashi/eventhub/blob/main/docs/ARCHITECTURE.md)
- [[API og sanntid]]
- [[Oppsett lokalt]]
- [[Home]]