# Patria Account

A responsive account-management portal for Patria Mail, inspired by the organization and navigation patterns of Google Account.

## Current connection
- API: `https://patria-mail.mirpurentertainmentnetwork.workers.dev`
- Mail domain: `patriabd.top`
- Registration and sign-in use the Patria Mail Worker API.
- Authentication token is stored in browser localStorage.

## Run locally
Serve this folder with any static web server, for example:
```bash
npx serve .
```

## Deploy
Deploy as a static site and map `account.patriabd.top` to the deployment. Configure the Patria Mail Worker CORS allowlist to include the exact account-site origin.

## Implementation status
The dashboard, responsive navigation, registration, sign-in, sign-out, and local profile/preferences interactions are implemented. Profile fields and privacy preferences currently persist in the browser only. Family, billing, saved-password vault, linked-app OAuth, agent grants, two-step verification, device/session management, account export/deletion, and server-side profile/password updates require additional authenticated backend endpoints and database tables; the UI deliberately does not pretend these are active.
