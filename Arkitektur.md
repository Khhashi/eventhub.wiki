# Hvordan Møteplass er bygget

Møteplass har en nettside, en server og en database. Serveren bruker Express. Den viser nettsiden og tar imot data fra appen. MongoDB lagrer brukere, arrangementer og påmeldinger.

## Slik henger delene sammen

~~~mermaid
flowchart LR
    Browser[React i nettleser] -->|REST /api| Express[Express API]
    Browser <-->|Socket.IO| Express
    Express -->|Mongoose| Mongo[(MongoDB)]
    Browser -->|OAuth 2.0| Google[Google]
    Browser -->|adresser og kart| Places[Kartverket / OpenStreetMap]
~~~

Når du utvikler lokalt, kjører Vite på port 5173 og API-et på port 3000. I produksjon leverer Express den ferdige nettsiden.

## Serveren

En forespørsel går fra en adresse (route), gjennom kontroller og sjekker, før serveren leser eller lagrer data med Mongoose.

| Del | Hva den gjør |
|---|---|
| Routes | Kobler en adresse og en HTTP-handling til riktig kode |
| Middleware | Sjekker innlogging, rolle, ID og data. Setter også sikkerhetsregler og håndterer feil. |
| Controllers | Håndterer arrangementer, påmeldinger, eierskap og svar til nettsiden |
| Models | Beskriver brukere og arrangementer i MongoDB |
| Socket.IO | Sjekker innlogging og sender endringer til dem som bruker appen |

## Nettsiden

React viser sidene og bruker deler som kan gjenbrukes. API-kall ligger samlet i egne filer. Socket.IO viser nye arrangementer og påmeldinger uten at siden må lastes på nytt. Leaflet og OpenStreetMap viser kartet. Kartverket og Geonorge foreslår norske adresser.

## Data og tilgang

Hvert arrangement har én arrangør (createdBy) og en liste med påmeldte (attendees).

- Alle kan se arrangementer.
- Bare en innlogget arrangør eller admin kan lage arrangementer.
- Bare arrangøren eller en admin kan endre eller slette arrangementet.
- Du må være logget inn for å melde deg på eller av.

Hvis et arrangement har et maks antall plasser, får de første påmeldte plass. Resten står på venteliste. Når noen melder seg av, får neste person plass.

## Innlogging og sikkerhet

- Du kan logge inn med Google eller e-post og passord.
- Passord lagres som en sikker hash. Innloggingstokenet lagres i en httpOnly-cookie som JavaScript ikke kan lese.
- Serveren sjekker data og bilder, begrenser forespørsler og setter sikkerhetsregler for nettleseren.
- Serveren sjekker alltid hvem som har tilgang. Det holder ikke å skjule en knapp på nettsiden.
- Hemmeligheter lagres som miljøvariabler, ikke i Git-repoet.

## Les mer

- [Detaljert arkitektur og diagrammer](https://github.com/Khhashi/eventhub/blob/main/docs/ARCHITECTURE.md)
- [[API og sanntid]]
- [[Oppsett lokalt]]
- [[Home]]