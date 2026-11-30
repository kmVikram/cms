# Content Pipeline CMS

The R1 CMS app is built with Next.js and Firebase. It uses Firebase Authentication and Cloud Firestore; file links and media remain in Google Drive.

## Local development

1. Copy `.env.example` to `.env.local`.
2. In Firebase Console, open project `cmspro-d8104`, register a Web app, and copy its Web app configuration values into `.env.local`.
3. Install dependencies and start the app:

   ```bash
   npm ci
   npm run dev
   ```

Required variables are listed in `.env.example`. Firebase Web API keys identify the project and are intended for client configuration; Firestore Security Rules and Authentication configuration provide access control. Do not add service-account credentials or other private keys to `NEXT_PUBLIC_*` variables.

Local development currently connects directly to the production Firebase project. Changes made through the app can affect production data. No emulator is configured.

## Checks

```bash
npm run lint
npm run typecheck
npm run build
```

The production build uses Next.js's Webpack builder so it can run in restricted environments that block Turbopack's local port binding. The GitHub Actions workflow runs these checks for pull requests and pushes to `main`. It does not deploy or write to Firebase.

## Firebase configuration and deployment

`firebase.json` points the Firebase CLI at `firestore.rules` and `firestore.indexes.json`; `.firebaserc` selects `cmspro-d8104` by default. Review rules and indexes before deploying them. All direct client writes to protected collections are denied; R1 writes must go through the trusted server-side API described in `docs/r1-api-contract.md`.

Firebase App Hosting is configured with `apphosting.yaml`. When creating its backend, select this repository, set the app root directory to `cms-app`, use `main` as the live branch, and configure the Firebase Web app values as backend environment variables. App Hosting requires a GitHub connection and Firebase project permissions; backend creation and deployment are performed in Firebase Console or with the Firebase CLI.
