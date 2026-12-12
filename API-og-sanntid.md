# API og oppdateringer

Møteplass-appen bruker API-et til å hente og endre data. Forespørsler og svar er i JSON. Datoer følger ISO 8601 i UTC.

- I produksjon: `https://eventmeeting-f3eu.onrender.com/api`
- Lokalt: `http://localhost:3000/api`

## Sjekk om appen kjører

`GET /health` svarer med `{ "status": "ok" }` når serveren virker.

## Innlogging

| Metode | Adresse | Hvem kan bruke den | Hva den gjør |
|---|---|---|---|
| GET | `/auth/google` | Alle | Starter Google-innlogging |
| GET | `/auth/google/callback` | Alle | Tar imot svaret fra Google og sjekker at det kom fra riktig nettleser |
| POST | `/auth/register` | Alle | Lager konto med navn, e-post og passord |
| POST | `/auth/login` | Alle | Logger inn med e-post og passord |
| POST | `/auth/logout` | Alle | Logger ut og sletter innloggings-cookien |
| GET | `/auth/me` | Innlogget | Viser hvem som er logget inn |
| GET | `/auth/profile` | Innlogget | Viser profilen, egne arrangementer og påmeldinger |

## Arrangementer

| Metode | Adresse | Hvem kan bruke den | Hva den gjør |
|---|---|---|---|
| GET | `/events` | Alle | Viser arrangementer sortert etter dato |
| GET | `/events/:id` | Alle | Viser ett arrangement |
| GET | `/events/:id/image` | Alle | Henter bildet til arrangementet |
| POST | `/events` | Arrangør eller admin | Lager et arrangement |
| PUT | `/events/:id` | Arrangøren eller admin | Endrer arrangementet |
| DELETE | `/events/:id` | Arrangøren eller admin | Sletter arrangementet |
| POST | `/events/:id/register` | Innlogget | Melder brukeren på |
| POST | `/events/:id/unregister` | Innlogget | Melder brukeren av |

Et arrangement har tittel, beskrivelse, dato, sted og kategori. Klokkeslett, maks antall plasser og bilde er valgfritt. Bilder sendes som data-URL. JPEG, PNG og WebP støttes.

## Roller og påmelding

Alle kan lese arrangementer. Du må være innlogget som arrangør eller admin for å lage et arrangement. Bare arrangøren eller en admin kan endre eller slette det. Du må være innlogget for å melde deg på.

Du kan ikke melde deg på samme arrangement to ganger eller på et arrangement som er over. Hvis arrangementet har et maks antall plasser, får de første påmeldte plass. Resten står på venteliste. Når noen melder seg av, får neste person plass.

## Oppdateringer med en gang

Socket.IO krever innlogging. Serveren sender disse beskjedene til tilkoblede brukere:

| Hendelse | Hva den inneholder |
|---|---|
| `eventCreated` | Et nytt arrangement |
| `eventUpdated` | Et endret arrangement |
| `eventDeleted` | ID-en til et slettet arrangement |
| `eventRegistrationUpdated` | Arrangementet og den oppdaterte påmeldingslisten |

Nettsiden oppdaterer arrangementslisten når den får en slik beskjed.

## Feil og grenser

Feilsvar har formen `{ "message": "..." }`.

| Status | Hva det betyr |
|---|---|
| 400 | Data eller handling er ugyldig |
| 401 | Du er ikke logget inn, eller innloggingen har gått ut |
| 403 | Du mangler tilgang, eller forespørselen kommer fra et ukjent nettsted |
| 404 | Innholdet finnes ikke |
| 429 | Du har sendt for mange forespørsler |
| 500 | Det skjedde en uventet feil på serveren |

API-et setter grenser for mislykkede innlogginger og endringer per IP-adresse. Se [API-dokumentasjonen i repoet](https://github.com/Khhashi/eventhub/blob/main/docs/API.md) for alle feltene og eksemplene.

Tilbake til [[Home]] · [[Arkitektur]]