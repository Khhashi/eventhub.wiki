# Møteplass (EventHub)

Møteplass gjør det enkelt å finne, opprette og delta på arrangementer. Appen kombinerer et React-grensesnitt med et Express-API, MongoDB og sanntidsoppdateringer.

**[Åpne demoen](https://eventmeeting-f3eu.onrender.com/events)** · [Kildekode](https://github.com/Khhashi/eventhub) · [README](https://github.com/Khhashi/eventhub#readme)

## Dette kan du gjøre

- Bla gjennom, søke etter og filtrere arrangementer.
- Se arrangementer på kart og åpne detaljer om sted, dato og klokkeslett.
- Opprette og administrere arrangementer med bilde og valgfritt deltakerantall.
- Melde deg på eller av. Når et arrangement er fullt, brukes venteliste.
- Se oppdateringer i sanntid når arrangementer eller påmeldinger endres.
- Logge inn med Google eller e-post og passord.

## Teknologi

| Område | Teknologi |
|---|---|
| Grensesnitt | React, Vite, React Router |
| API | Node.js, Express 5 |
| Data | MongoDB, Mongoose |
| Innlogging | Google OAuth 2.0, JWT i httpOnly-cookie |
| Kart | Leaflet, OpenStreetMap, Kartverket/Geonorge |
| Sanntid | Socket.IO |
| Kvalitet | Vitest, Testing Library, Supertest, GitHub Actions, CodeQL |
| Drift | Render |

## Kom i gang

Se [[Oppsett lokalt]] for krav, miljøvariabler og kommandoer. Appen krever Node.js 22, MongoDB og Google OAuth-klient for lokal innlogging.

## Dokumentasjon

- [[Arkitektur]] – komponenter, dataflyt og tilgangsstyring.
- [[API og sanntid]] – endepunkter, roller og Socket.IO-hendelser.
- [[Testing og utrulling]] – tester, CI og produksjonsdrift.
- [API-dokumentasjon i repoet](https://github.com/Khhashi/eventhub/blob/main/docs/API.md)
- [Arkitekturdokument i repoet](https://github.com/Khhashi/eventhub/blob/main/docs/ARCHITECTURE.md)

## Sikkerhet

Tilgang kontrolleres på serveren. Bare arrangøren eller en administrator kan endre eller slette et arrangement. Innloggingstoken lagres i en httpOnly-cookie, og serveren bruker validering, sikkerhetsheadere og grenser for forespørsler.

Se [sikkerhetspolicyen](https://github.com/Khhashi/eventhub/blob/main/SECURITY.md) for rapportering av sårbarheter.