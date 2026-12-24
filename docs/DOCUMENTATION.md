# Moody Documentation

## Overview
Moody is a mood journal web app built with HTML, CSS, JavaScript and Firebase.
## Architecture

```mermaid
flowchart LR
    U[User] --> A[Web App<br/>HTML, CSS, JS]
    H[Firebase Hosting] -->|serves| A
    A -->|sign in| Auth[Firebase Authentication]
    A -->|create, read, update, delete| DB[(Cloud Firestore)]
    R[Security Rules] -->|protect| DB
```

## Features
- Sign in with Google or email/password
- Create, view, edit and delete mood entries
- Filter entries by Today, Week, Month or All

## Project Structure
- `src/`: application code and assets
- `firebase/`: Firestore rules and indexes
- `docs/`: documentation and screenshots

## Run Locally
1. `npm install -g firebase-tools`
2. `firebase login`
3. `firebase serve --only hosting`
4. Open http://localhost:5000

## Deployment
`firebase deploy` (requires access to the Firebase project)

## Security
Firestore rules restrict each user to their own data.