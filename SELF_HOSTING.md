# Self-hosting plan for Raj (phone-only, no computer)

Fork of signalapp/Signal-Server. Original credit and AGPL-3.0 license stay as they are. Do not put any secret, password, API key, or phone number in this repository.

## First answer: is there a design / UI in this source?

No. This repository has no app design and no user interface. It is only the backend server (Java service + websocket-resources + api-doc). The design/UI lives in the client apps: mollyim-android (phone) and Signal-Desktop (computer .exe). Running this server alone gives no screen to log in on.

## Goal and the hard truth about no-QR login

Goal: enter a phone number in the computer app and log in with an SMS code, no QR scan.

- Signal Desktop is built as a secondary (linked) device. Its normal login is QR linking to a primary phone. Pointing it at a new server does not remove the QR step.
- Number + SMS code registration is the primary-device flow, which today lives in the Android/iOS app. To do it in the .exe, the Desktop client needs new primary-registration code (verification session, SMS code entry, identity keys, prekeys, profile, PIN/backup handling). That is a client change, not only a server change.
- A private server also means a separate network: accounts on this server cannot message people on the real Signal/Molly network, and the same number registered here is a different account.

## What a real deployment needs (from service/config/sample.yml)

1. A server that stays on 24x7 (a cloud VM/VPS; a phone cannot host this). Java 27 (see .java-version), Maven build: ./mvnw package -DskipTests, then run the service jar with a config file based on service/config/sample.yml.
2. A domain name + TLS certificate (for example chat.your-domain.example, cdn.*, storage.*, svr.*, registration.*). Clients pin certificates, so the domain and CA must match what is built into the apps.
3. Databases: Amazon DynamoDB tables (accounts, profiles, keys, verification sessions, and many more listed under dynamoDbTables), FoundationDB for messages (foundationDbMessages), and Redis clusters (cache, pubsub, push scheduler, rate limiters).
4. Object storage: S3/GCS buckets for attachments, CDN, prekeys, dynamic config, and backups (gcpAttachments, cdn, pagedSingleUseKEMPreKeyStore, dynamicConfig).
5. Separate Signal services that sample.yml points to: registration service (sends/validates SMS verification codes), storage service, SVR2/SVRB (PIN recovery), contact discovery (directoryV2), key transparency, and a TURN server for calls. Each needs its own deployment and shared secrets.
6. Push: FCM credentials for Android and APN keys for iOS (fcm, apn in sample.yml). Without these, messages arrive late or only when the app is open.
7. SMS provider: verification codes are sent through the registration service using a paid SMS provider (for example Twilio or similar). This costs money per SMS and needs sender/DLT compliance in India. Do not buy anything until the cost is approved.
8. Secrets bundle: copy service/config/sample-secrets-bundle.yml shape, fill real values only on the server / in GitHub Secrets, never in git.

## Rough cost (estimate only, not a quote)

- Small cloud VM + domain: roughly Rs 500-2,000/month for a tiny test setup, more for reliability.
- DynamoDB, S3/GCS, Redis, backups, monitoring: usage-based, roughly Rs 500-3,000+/month even for few users because many services must stay on.
- SMS: per-message charge plus provider account/number fees; budget separately and approve before buying.
- GitHub itself: free for public repos; Actions build minutes are free within plan limits. GitHub cannot host the live server (no 24x7 server, no inbound ports for clients).

## Phone-only workflow

1. Use GitHub in the phone browser to review and merge changes; use the Actions tab to run the manual build-check workflow in this repo.
2. Rent the VM and domain from the phone browser only after approving the monthly cost. Use the provider web console / SSH-in-browser to install Docker and Java; no home computer is needed.
3. Put secrets in the VM config files or GitHub Secrets from the phone. Never commit them.
4. Build the Android and Desktop apps with GitHub Actions in their own forks, download the APK/.exe to the phone/computer, and test with a spare number first.

## Where the clients must change (report only, not changed yet)

### Phone: aesthetic-dhruv/mollyim-android
- app/build.gradle.kts (around lines 191-198): SIGNAL_URL https://chat.signal.org, SIGNAL_CDN_URL, SIGNAL_CDN2_URL, SIGNAL_CDN3_URL, SIGNAL_STORAGE_URL, SIGNAL_DIRECTORY_URL, SIGNAL_CDSI_URL, SIGNAL_SFU_URL, SIGNAL_CONTENT_PROXY_URL, SIGNAL_PROXY_URL, SIGNAL_CHALLENGE_URL, plus SIGNAL_SERVICE_PUBLIC_KEY / CDSI / SFU / username public keys.
- lib/libsignal-service/src/main/java/org/whispersystems/signalservice/internal/configuration/SignalServiceNetworkAccess.kt: HOSTNAMES / certificate pinning for chat, storage, cds, sfu, content-proxy, proxy, updates, svrb, registration.
- Also: FCM sender config, updates URL, and any backup (SVRB) host must match the new server.

### Computer: aesthetic-dhruv/Signal-Desktop (.exe)
- config/production.json and config/default.json: serverUrl (https://chat.signal.org), storageUrl, directoryUrl, cdn 0/2/3, challengeUrl, contentProxyUrl, certificateAuthority, genericServerPublicParams, updates URL.
- ts/textsecure/WebAPI.preload.ts and ts/updater/got.main.ts use certificateAuthority from config.
- New work for no-QR login: add a primary registration flow (number entry, SMS code, keys) to the Desktop UI and account manager. This does not exist today; QR linking is the current flow.

## What is prepared in this fork

- SELF_HOSTING.md: this plan.
- deploy/docker-compose.yml: local/test dependencies only (Redis, DynamoDB Local, MinIO). It is not a complete production server.
- deploy/.env.example: names of settings/secrets needed, with placeholder values only.
- .github/workflows/build-check.yml: manual GitHub Actions build check (Java 27, Maven package, tests skipped) so the server can be built from a phone.

## Next decisions for Raj

1. Approve or reject monthly server + domain + SMS cost.
2. Choose the domain name.
3. Decide: private network only for own users (yes/no), knowing it cannot talk to real Signal users.
4. Approve the bigger Desktop work for number+SMS login without QR.
