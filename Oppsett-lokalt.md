# Oppsett lokalt

Denne siden viser hvordan du starter Møteplass på din egen maskin.

## Krav

- Node.js 22
- MongoDB lokalt eller en MongoDB-tilkoblingsstreng
- Google OAuth-klient for å teste Google-innlogging

## 1. Installer avhengigheter

Klon repoet og installer pakkene fra rotmappen:

```bash
git clone https://github.com/Khhashi/eventhub.git
cd eventhub
npm install
npm install --prefix server
npm install --prefix client
```

## 2. Sett opp miljøvariabler

Kopier eksempelfilen:

```bash
cp server/.env.example server/.env
```

Fyll inn verdiene i `server/.env`:

| Variabel | Beskrivelse |
|---|---|
| `PORT` | Port for API-et, vanligvis `3000` lokalt |
| `MONGO_URI` | MongoDB-tilkobling, for eksempel lokal database på `127.0.0.1:27017` |
| `JWT_SECRET` | Lang, tilfeldig hemmelighet for signering av innloggingstoken |
| `CLIENT_URL` | Frontendens adresse, vanligvis `http://localhost:5173` |
| `GOOGLE_CLIENT_ID` | OAuth-klient-ID fra Google Cloud |
| `GOOGLE_CLIENT_SECRET` | OAuth-klienthemmelighet fra Google Cloud |
| `GOOGLE_REDIRECT_URI` | Tilbakestien, vanligvis `http://localhost:3000/api/auth/google/callback` |
| `NODE_ENV` | Bruk `development` lokalt |
| `TRUST_PROXY` | Antall proxyer foran appen; standarden er `1` |

Ikke legg `server/.env` eller hemmeligheter i Git.

## 3. Konfigurer Google OAuth

Opprett en OAuth 2.0-klient i Google Cloud Console. Legg til denne autoriserte redirect-URI-en:

```
http://localhost:3000/api/auth/google/callback
```

Bruk klient-ID og klienthemmelighet i `server/.env`. Kontroller at `CLIENT_URL` peker til `http://localhost:5173`.

## 4. Start appen

Start MongoDB, og kjør fra repoets rotmappe:

```bash
npm run dev
```

- Frontend: [http://localhost:5173](http://localhost:5173)
- API: [http://localhost:3000](http://localhost:3000)
- Helsesjekk: [http://localhost:3000/health](http://localhost:3000/health)

## Docker

Repoet har også Docker Compose-oppsett:

```bash
docker-compose up
```

Se [docker-compose.yml](https://github.com/Khhashi/eventhub/blob/main/docker-compose.yml) for tjenestene som startes.

## Feilsøking

- **API-et kobler ikke til databasen:** Kontroller at MongoDB kjører, og at `MONGO_URI` er riktig.
- **Google-innlogging feiler:** Kontroller redirect-URI, klient-ID, hemmelighet og at callback-adressen er identisk i Google Cloud og `server/.env`.
- **Nettleseren får ikke kontakt med API-et:** Kontroller at serveren kjører på port 3000 og at `CLIENT_URL` er `http://localhost:5173`.

Tilbake til [[Home]].