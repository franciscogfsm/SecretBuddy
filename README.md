<div align="center">

<img src="app/assets/icon.png" width="96" alt="SecretBuddy logo">

# SecretBuddy

**Send photos. Keep privacy.**

Get paired with a stranger every day and swap photos of your day, anonymously.<br>
At night you both get one chance to reveal who you are. By midnight, the photos are gone.

[![Stars](https://img.shields.io/github/stars/franciscogfsm/SecretBuddy?style=flat&color=E3B341)](https://github.com/franciscogfsm/SecretBuddy/stargazers)
[![Licence](https://img.shields.io/github/license/franciscogfsm/SecretBuddy?style=flat&label=licence&color=A42E2B)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/franciscogfsm/SecretBuddy?style=flat&label=updated&color=2EA043)](https://github.com/franciscogfsm/SecretBuddy/commits)
[![Top language](https://img.shields.io/github/languages/top/franciscogfsm/SecretBuddy?style=flat&color=0969DA)](https://github.com/franciscogfsm/SecretBuddy)
[![Platform](https://img.shields.io/badge/iOS%20%C2%B7%20Android-Expo-000020?style=flat&logo=expo&logoColor=white)](#run-it)

### [Visit the website](https://secret-buddy-web.vercel.app)

<sub>React Native · Expo · Firebase · Now in beta</sub>

<br>

<img src="docs/assets/screenshot.webp" width="820" alt="SecretBuddy: send photos, keep privacy">

</div>

## How it works

| 1. Get paired | 2. Share your day | 3. Reveal, or don't |
| --- | --- | --- |
| Join a pool in the morning (8:00 to 13:00) or the afternoon (13:00 to 16:00). SecretBuddy pairs you with a friend, someone from your country or anyone in the world. | Photo challenges pop up through the day: the view from your window, what you're drinking. Back camera only, no selfies. | Between 21:00 and 22:00 the reveal window opens. Share at least one photo and you can tap to reveal who your buddy was. Then decide whether to keep talking. |

## What you get

- **Anonymous by default.** Your buddy only sees your photos until you both reach the reveal.
- **Three ways to play.** Friends, Country or World mode, picked before every pairing.
- **Photos that disappear.** A scheduled Cloud Function hides photos after their viewing window and deletes them for good after 24 hours.
- **Stories.** Short vertical photo stories for your friends.
- **Friends.** Search, add, accept and decline, with profiles and a 100-character bio.
- **Safety built in.** Block and report any user, photo or message; reports go to a moderation queue.
- **Private profile.** Hide your age, and keep your identity sealed until you choose to reveal it.

## Run it

```bash
cd app
npm install
npx expo start
```

Scan the QR code with Expo Go, or run `npx expo run:android` / `npx expo run:ios` for a native build.
The app needs a Firebase project (Authentication, Firestore and Storage); the security rules are in
[`app/FIRESTORE_SECURITY_RULES.rules`](app/FIRESTORE_SECURITY_RULES.rules) and
[`app/STORAGE_SECURITY_RULES.rules`](app/STORAGE_SECURITY_RULES.rules).

## Layout

```
app/          the React Native app (Expo)
functions/    Firebase Cloud Functions: photo clean-up
server/       Node.js + Express API
docs/         development notes and screenshots
```

The full feature walkthrough, data model and screen-by-screen notes are in
[`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md). Deployment, security and legal docs:
[`DEPLOYMENT_GUIDE.md`](DEPLOYMENT_GUIDE.md) · [`SECURITY.md`](SECURITY.md) ·
[`PRIVACY_POLICY.md`](PRIVACY_POLICY.md) · [`TERMS_OF_SERVICE.md`](TERMS_OF_SERVICE.md).

## Related

- [**Secret-Buddy-web**](https://github.com/franciscogfsm/Secret-Buddy-web): the website and legal pages.

## Licence

[MIT](LICENSE) © Francisco Martins
