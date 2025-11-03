# Keycloak Demo Project

A small demo repository demonstrating a backend + React (Vite) client with Keycloak integration. The project contains a minimal Node/Express backend and a React front-end that uses `keycloak-js`.

## What this repo contains

- `index.js` — entry point for the backend server (Node + Express).
- `package.json` (root) — backend dependencies and scripts.
- `react/` — React (Vite) application (client).
  - `react/package.json` — client dependencies and scripts.
  - `react/src/` — React source (components, hooks, etc.).
- `Routes/` — server route helpers (for example `authenticate.js`, `documents.js`).

## Requirements

- Node.js (v16+ recommended)
- npm (or Yarn)
- A Keycloak server (if you want to exercise authentication flows). The client uses `keycloak-js` in the React app; you must configure realm/client/URLs.

## Quick start (development)

1. Clone the repository (if not already):

   git clone <repo-url>
   cd keycloakdemo1

2. Install and run the backend

   - Install dependencies for the backend:

     cd /path/to/keycloakdemo1
     npm install

   - Start the backend:

     npm run start

     Note: `start` runs `nodemon index.js` according to the root `package.json`. If you don't have `nodemon` installed globally, either install it as a dev dependency (`npm install --save-dev nodemon`) or run the server directly with:

     node index.js

3. Install and run the React client

   - Open a separate terminal and install dependencies for the client:

     cd react
     npm install

   - Start the dev server (Vite):

     npm run dev

   - The client will typically serve on `http://localhost:5173` (Vite default). Use the URL printed by Vite.

## Build for production

- Backend: build isn't included for the backend (it's a Node app). Deploy `index.js` / server files to your Node hosting environment.

- Client:

  cd react
  npm run build
  npm run preview # to preview the built site locally

## Environment / Keycloak configuration

- The backend uses `dotenv` (see `package.json`), so environment variables (e.g., database, Keycloak introspection URL, client credentials) should be placed in a `.env` file at the repo root and loaded in `index.js`.

- The React app uses `keycloak-js`. You must configure Keycloak initialization settings in the client code (commonly in a hook or a Keycloak wrapper). Look in `react/src/hooks/useAuth.jsx` for how Keycloak is being initialized and where to set the `url`, `realm`, and `clientId`.

Suggested sample `.env` entries (adjust to your Keycloak instance):

KEYCLOAK_URL=https://keycloak.example.com
KEYCLOAK_REALM=myrealm
KEYCLOAK_CLIENT_ID=myclient

Note: Do NOT commit any secrets to version control.

## Project structure (high level)

- `/index.js` — backend server startup.
- `/package.json` — backend scripts. (start -> `nodemon index.js`)
- `/react/` — client app using Vite. (scripts: `dev`, `build`, `preview`)
- `/Routes/` — route handlers used by the backend (e.g., `authenticate.js`, `documents.js`).

## Useful commands summary

From repo root:

- Start backend (development):
  npm install
  npm run start

- Start client (development):
  cd react
  npm install
  npm run dev

- Build client for production:
  cd react
  npm run build

## Troubleshooting

- If `npm run start` fails because `nodemon` is not found, run `npm install --save-dev nodemon` or use `node index.js`.
- If the client cannot reach the backend due to CORS, ensure the backend allows requests from the Vite dev origin (e.g., `http://localhost:5173`).
- If Keycloak authentication fails, verify client URL, realm, and client ID; ensure redirect URIs are configured in Keycloak.

## Next steps / improvements

- Add a `.env.example` with the expected environment variables (without secrets).
- Add instructions or scripts to run both client and server concurrently (e.g., using `concurrently` or a Docker Compose stack).
- Add tests for backend routes and a small integration test for auth flows.

## License & contact

Add your preferred license here (LICENSE file) and contact/maintainer info.

---

(README generated and includes the discovered scripts from `package.json` files in the repo.)
