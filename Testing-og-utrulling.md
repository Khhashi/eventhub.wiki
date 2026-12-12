# Tester og publisering

## Kjør testene lokalt

Kjør alle testene fra hovedmappen:

```bash
npm test
```

Kjør bare server- eller klienttestene:

```bash
npm test --prefix server
npm test --prefix client
```

Sjekk klientkoden:

```bash
npm run lint --prefix client
```

Servertestene starter en midlertidig MongoDB. Første gang kan det ta litt lengre tid fordi testdatabasen må lastes ned.

## Før du sender inn endringen

- Kjør testene og kontrollene som gjelder for endringen.
- Sjekk at funksjonene du har endret virker på mobil og PC.
- Ikke legg inn miljøfiler, nøkler eller ekte brukerdata.
- Oppdater README eller annen dokumentasjon hvis oppførsel eller oppsett er endret.

## Automatiske sjekker

GitHub Actions tester endringene. CodeQL ser etter sikkerhetsfeil. Dependabot foreslår oppdateringer av pakkene appen bruker.

- [CI-sjekker](https://github.com/Khhashi/eventhub/actions/workflows/ci.yml)
- [CodeQL-sjekker](https://github.com/Khhashi/eventhub/actions/workflows/codeql.yml)
- [Alle GitHub Actions](https://github.com/Khhashi/eventhub/actions)

## Bygg appen

Kjør fra hovedmappen:

```bash
npm run build
npm start
```

Bygget lager filene som skal brukes i produksjon. Serveren håndterer API-et og viser nettsiden.

## Publiser appen

Live-demoen kjører på [Render](https://eventmeeting-f3eu.onrender.com/events). Appen trenger en MongoDB-database og miljøvariabler for database, JWT, nettsideadresse og Google OAuth.

Bruk egne verdier for produksjon. Ikke kopier lokale nøkler til Git eller dokumentasjonen.

Etter publisering, åpne `/health` for å sjekke at serveren svarer. Prøv også innlogging, arrangementslisten, kartet og påmelding.

## Les mer

- [[Oppsett lokalt]]
- [[API og sanntid]]
- [Bidragsguide](https://github.com/Khhashi/eventhub/blob/main/CONTRIBUTING.md)
- [Sikkerhetspolicy](https://github.com/Khhashi/eventhub/blob/main/SECURITY.md)
- [[Home]]