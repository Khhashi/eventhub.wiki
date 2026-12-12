# Start Møteplass på din maskin

Følg stegene under for å kjøre Møteplass lokalt.

## Du trenger

- Node.js 22
- MongoDB lokalt, eller en tilkobling til en MongoDB-database
- En Google OAuth-klient hvis du vil teste Google-innlogging

## Installer pakkene

Klon repoet og installer pakkene fra hovedmappen:

```bash
git clone https://github.com/Khhashi/eventhub.git
cd eventhub
npm install
npm install --prefix server
npm install --prefix client
```

## Sett opp miljøet

Lag en kopi av eksempelfilen:

```bash
cp server/.env.example server/.env
```

Legg inn verdiene i `server/.env`:

| Navn | Hva det brukes til |
|---|---|
| `PORT` | Porten til API-et. Bruk vanligvis `3000` lokalt. |
| `MONGO_URI` | Adresse til MongoDB, for eksempel en lokal database på `127.0.0.1:27017`. |
| `JWT_SECRET` | En lang, tilfeldig hemmelighet som sikrer innloggingstokenet. |
| `CLIENT_URL` | Adressen til nettsiden, vanligvis `http://localhost:5173`. |
| `GOOGLE_CLIENT_ID` | Klient-ID fra Google Cloud. |
| `GOOGLE_CLIENT_SECRET` | Klienthemmelighet fra Google Cloud. |
| `GOOGLE_REDIRECT_URI` | Adressen Google sender brukeren tilbake til: `http://localhost:3000/api/auth/google/callback`. |
| `NODE_ENV` | Sett til `development` lokalt. |
| `TRUST_PROXY` | Antall proxyer foran appen. Standardverdien er `1`. |

Ikke legg `server/.env` eller hemmeligheter i Git.

## Sett opp Google-innlogging

Lag en OAuth 2.0-klient i Google Cloud Console. Legg til denne adressen som godkjent returadresse:

```
http://localhost:3000/api/auth/google/callback
```

Kopier klient-ID og klienthemmelighet til `server/.env`. Sjekk at `CLIENT_URL` er `http://localhost:5173`.

## Start appen

Start MongoDB. Kjør så denne kommandoen fra hovedmappen:

```bash
npm run dev
```

- Nettside: [http://localhost:5173](http://localhost:5173)
- API: [http://localhost:3000](http://localhost:3000)
- Helsesjekk: [http://localhost:3000/health](http://localhost:3000/health)

## Start med Docker

```bash
docker-compose up
```

Se [docker-compose.yml](https://github.com/Khhashi/eventhub/blob/main/docker-compose.yml) for hvilke tjenester som starter.

## Hvis noe ikke virker

- **API-et finner ikke databasen:** Sjekk at MongoDB kjører, og at `MONGO_URI` er riktig.
- **Google-innlogging virker ikke:** Sjekk returadressen, klient-ID-en og hemmeligheten både i Google Cloud og i `server/.env`.
- **Nettsiden får ikke kontakt med API-et:** Sjekk at serveren bruker port `3000` og at `CLIENT_URL` er `http://localhost:5173`.

Tilbake til [[Home]].