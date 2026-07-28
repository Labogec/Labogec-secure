# LABOGEC QR Secure v4 — Google Sheets Edition

Application PWA de génération / vérification de QR codes géotechniques sécurisés (HMAC-SHA256 + ECDSA P-256).

**Backend central : Google Sheets + Apps Script** (plus de Firebase).

---

## 1. Déployer le backend Google Sheets

1. Créez une [Google Sheet](https://sheets.google.com) vide (ex. `LABOGEC QR Central`).
2. Menu **Extensions → Apps Script**.
3. Effacez le code par défaut et collez le contenu de `docs/Code.gs`.
4. Enregistrez le projet (💾).
5. **Déployer → Nouvelle deployment** :
   - Type : **Application Web**
   - Description : `LABOGEC QR API`
   - Exécuter en tant que : **Moi**
   - Qui y a accès : **Tout le monde**
6. Cliquez **Déployer**, autorisez le compte Google, puis **copiez l’URL** (`https://script.google.com/macros/s/.../exec`).

Les onglets `Users` et `QRCodes` sont créés automatiquement au premier appel.

---

## 2. Configurer l’application web

Ouvrez `index.html` et remplacez :

```js
const SHEETS_WEBAPP_URL = "COLLER_ICI_URL_APPS_SCRIPT";
```

par votre URL de déploiement, par exemple :

```js
const SHEETS_WEBAPP_URL = "https://script.google.com/macros/s/AKfycb.../exec";
```

---

## 3. Tester dans le navigateur

- Servez les fichiers via un serveur local (pas `file://`) :
  ```bash
  npx serve .
  ```
- Ouvrez `http://localhost:3000`
- Créez un compte → générez un QR → vérifiez qu’il apparaît dans la Sheet.

### Fonctionnalités conservées
- Signature **HMAC-SHA256** + **ECDSA P-256** dans chaque QR
- Scan caméra / collage
- Galerie, stats, export CSV
- Mode hors-ligne (localStorage) + sync Sheets à la reconnexion
- Notifications in-app quand un autre agent ajoute un QR (polling 8 s)

---

## 4. Android Studio (WebView)

Un squelette Android minimal est fourni dans `android-webview/`.

### Option A — WebView (rapide)

1. Ouvrez Android Studio → **Open** → dossier `android-webview`
2. Ou créez un projet **Empty Views Activity** puis copiez :
   - `MainActivity.java`
   - `activity_main.xml`
   - permissions dans `AndroidManifest.xml`
3. Placez les fichiers web dans `app/src/main/assets/` **ou** hébergez-les (GitHub Pages, Netlify, serveur interne) et chargez l’URL HTTPS.
4. Build → Run sur téléphone / émulateur.

**Important :** la caméra et le stockage nécessitent HTTPS (ou localhost). Hébergez la PWA plutôt que d’utiliser `file:///android_asset/`.

### Option B — PWA installable

Hébergez simplement les fichiers (Netlify / GitHub Pages / serveur entreprise).  
Sur Android Chrome : menu → **Installer l’application**.

---

## Structure des fichiers

```
labogec-qr-sheets/
├── index.html          ← Application complète
├── manifest.json
├── sw.js
├── icon-192.png
├── icon-512.png
├── docs/
│   └── Code.gs         ← Backend Apps Script
├── android-webview/    ← Squelette Android WebView
└── README.md
```

---

## Sécurité

- Mots de passe stockés en SHA-256 + salt côté Apps Script
- HMAC secret dérivé localement (Web Crypto)
- Clés ECDSA générées / stockées dans le navigateur (localStorage)
- Règles : seuls les utilisateurs authentifiés écrivent dans la Sheet via l’API

---

## Dépannage

| Problème | Solution |
|----------|----------|
| « Configurez SHEETS_WEBAPP_URL » | Collez l’URL `/exec` dans `index.html` |
| CORS / Failed to fetch | Redeployez Apps Script avec « Tout le monde » |
| Pas de nouvelles lignes dans la Sheet | Vérifiez les logs Apps Script (Exécutions) |
| Caméra bloquée Android | Utilisez HTTPS + permission CAMERA |
