# Patria Account

Google Account-inspired account management dashboard for Patria.

- Sign-in and registration are handled by the separate `pmbsiam/patria-logreg` project.
- Login: https://login.patriabd.top
- Account dashboard: https://account.patriabd.top
- Mailbox domain: `@patriabd.top`
- Auth API: https://patria-mail.mirpurentertainmentnetwork.workers.dev
- Successful login passes a bearer token in the URL fragment; the dashboard stores the signed-in account and provides an account picker for switching/additional accounts.

The core account creation, mailbox assignment, sign-in, sign-out and account-picker flow is connected to the Patria Mail Worker. Additional account services such as family groups, payments, password vault and agent grants require their own backend services and are not represented as active functionality.
