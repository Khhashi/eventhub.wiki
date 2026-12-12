# API og sanntid

API-et bruker JSON. Produksjonsbase er https://eventmeeting-f3eu.onrender.com/api. Lokalt brukes http://localhost:3000/api. Datoer sendes som ISO 8601 i UTC.

## Helsesjekk

~~~http
GET /health
~~~

Svar: { "status": "ok" }

## Innlogging

| Metode | Endepunkt | Tilgang | Bruk |
|---|---|---|---|
| GET | /auth/google | Offentlig | Starter Google OAuth |
| GET | /auth/google/callback | Offentlig | Mottar OAuth-svar og kontrollerer state |
| POST | /auth/register | Offentlig | Oppretter konto med navn, e-post og passord |
| POST | /auth/login | Offentlig | Logger inn med e-post og passord |
| POST | /auth/logout | Offentlig | Sletter innloggingscookien |
| GET | /auth/me | Innlogget | Henter aktiv bruker |
| GET | /auth/profile | Innlogget | Henter profil, egne arrangementer og påmeldinger |

## Arrangementer

| Metode | Endepunkt | Tilgang | Bruk |
|---|---|---|---|
| GET | /events | Offentlig | Henter arrangementer sortert på dato |
| GET | /events/:id | Offentlig | Henter ett arrangement |
| GET | /events/:id/image | Offentlig | Henter arrangementets bilde |
| POST | /events | Arrangør eller admin | Oppretter arrangement |
| PUT | /events/:id | Eier eller admin | Endrer arrangement |
| DELETE | /events/:id | Eier eller admin | Sletter arrangement |
| POST | /events/:id/register | Innlogget | Melder bruker på |
| POST | /events/:id/unregister | Innlogget | Melder bruker av |

Feltene for et arrangement inkluderer tittel, beskrivelse, dato, sted og kategori. Klokkeslett og kapasitet er valgfrie. Bilder sendes som data-URL; JPEG, PNG og WebP støttes.

## Roller og påmelding

Alle kan lese arrangementer. Opprettelse krever organizer eller admin. Endring og sletting krever at brukeren eier arrangementet eller er admin. Påmelding krever innlogging. Forsøk på å melde seg på to ganger eller på et utløpt arrangement avvises.

Hvis arrangementet har kapasitet, får de første deltakerne plass og resten står på venteliste. Rekkefølgen beholdes, slik at neste person flyttes opp når en plass åpnes.

## Sanntid med Socket.IO

Socket.IO krever innlogging. Serveren sender hendelser til tilkoblede klienter:

| Hendelse | Innhold |
|---|---|
| eventCreated | Det nye arrangementet |
| eventUpdated | Oppdatert arrangement |
| eventDeleted | ID-en til arrangementet |
| eventRegistrationUpdated | Arrangement med oppdaterte påmeldte |

Klienten oppdaterer arrangementslisten når relevante hendelser mottas.

## Feilsvar og grenser

Feil har formen { "message": "..." }.

| Status | Betydning |
|---|---|
| 400 | Ugyldige data eller handling |
| 401 | Ikke innlogget eller utløpt innlogging |
| 403 | Mangler tilgang eller ugyldig opprinnelse |
| 404 | Ressursen finnes ikke |
| 429 | For mange forespørsler |
| 500 | Uventet serverfeil |

API-et begrenser mislykkede innlogginger og endringer per IP-adresse. Se den fullstendige [API-dokumentasjonen i repoet](https://github.com/Khhashi/eventhub/blob/main/docs/API.md) for feltskjemaer og eksempler.

Tilbake til [[Home]] · [[Arkitektur]]