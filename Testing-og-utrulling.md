# Testing og utrulling

## Tester lokalt

Kjør alt fra repoets rotmappe:

~~~bash
npm test
~~~

Kjør bare én del:

~~~bash
npm test --prefix server
npm test --prefix client
~~~

Klientens lint-sjekk:

~~~bash
npm run lint --prefix client
~~~

Servertestene bruker en midlertidig MongoDB-instans. Første kjøring kan derfor bruke litt ekstra tid på å hente testdatabasen.

## Kontroller før du sender en endring

- Kjør relevante tester og lint.
- Kontroller at arrangementer, innlogging, påmelding og mobilvisning fungerer for endringen.
- Ikke legg inn miljøfiler, nøkler eller ekte brukerdata.
- Oppdater README eller dokumentasjon hvis oppførselen eller oppsettet endres.

## Kontinuerlig integrasjon

GitHub Actions kjører CI for endringer. Repoet har også CodeQL-sjekk for sikkerhet og Dependabot for avhengigheter.

- [CI-workflow](https://github.com/Khhashi/eventhub/actions/workflows/ci.yml)
- [CodeQL-workflow](https://github.com/Khhashi/eventhub/actions/workflows/codeql.yml)
- [GitHub Actions](https://github.com/Khhashi/eventhub/actions)

## Bygg appen

Fra repoets rotmappe:

~~~bash
npm run build
npm start
~~~

Byggesteget lager klientens produksjonsversjon. Serveren håndterer deretter API-et og leverer klientfilene.

## Produksjonsdrift

Live-demoen kjører på Render: [eventmeeting-f3eu.onrender.com/events](https://eventmeeting-f3eu.onrender.com/events). Ved utrulling må tjenesten ha en tilgjengelig MongoDB-database og miljøvariabler for database, JWT, frontendadresse og Google OAuth. Bruk produksjonens egne verdier; ikke kopier lokale hemmeligheter inn i dokumentasjon eller Git.

Etter utrulling kan du kontrollere at tjenesten svarer på /health og prøve innlogging, arrangementsoversikt, kart og påmelding i nettleseren.

## Lenker

- [[Oppsett lokalt]]
- [[API og sanntid]]
- [Bidragsguide](https://github.com/Khhashi/eventhub/blob/main/CONTRIBUTING.md)
- [Sikkerhetspolicy](https://github.com/Khhashi/eventhub/blob/main/SECURITY.md)
- [[Home]]