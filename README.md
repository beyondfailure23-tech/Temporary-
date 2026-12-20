# G2 Planner – Go Live (GitHub Pages + Firebase sync)

## 1. Firebase (one time)
1. console.firebase.google.com -> Add project (Analytics off is fine).
2. Build -> Firestore Database -> Create database (production mode). Open the Rules tab, paste firestore.rules, Publish.
3. Build -> Authentication -> Get started -> Sign-in method -> Google -> Enable.
4. Authentication -> Settings -> Authorized domains -> Add domain: YOURNAME.github.io
5. Project settings (gear) -> Your apps -> Web (</>) -> Register app -> copy the firebaseConfig values into firebase-config.js

## 2. GitHub Pages
1. New public repo (e.g. g2-planner). Upload ALL files from this folder (index.html, manifest.json, sw.js, firebase-config.js, icons).
2. Settings -> Pages -> Deploy from a branch -> main / (root) -> Save.
3. Link: https://YOURNAME.github.io/g2-planner/

## 3. Use
- Laptop and phone: open the link -> Sign in with Google (same account on both). Ticks sync in real time.
- Phone: browser menu -> Add to Home screen.
- Repo name changes the link; update the authorized domain only if your username changes.
