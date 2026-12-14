# Elimon Workshop

A shared, live editor for Elimon, moves, abilities, held items and status effects.

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and create a project (Analytics isn't needed).
2. Open **Firestore Database**, choose **Create database**, pick a region near you and start in **production mode**.
3. Open the **Rules** tab, paste this and click **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /elimon/{id}    { allow read, write: if true; }
    match /moves/{id}     { allow read, write: if true; }
    match /abilities/{id} { allow read, write: if true; }
    match /items/{id}     { allow read, write: if true; }
    match /effects/{id}   { allow read, write: if true; }
  }
}
```

**Warning:** this is open access. Anyone who finds your site or config can read, change or delete the data.

## 2. Get your config
In **Project settings > General > Your apps**, add a **Web** app (`</>`). Copy the config values into `firebase-config.js`. Keep the `window.firebaseConfig =` line, and don't paste the `import` lines.

Open `index.html` in a browser. The top should show **Synced**.

## 3. Publish on GitHub Pages
1. Create a GitHub repository and upload `index.html`, `firebase-config.js` and `README.md` to its root.
2. Go to **Settings > Pages**, set **Deploy from a branch**, choose `main` and `/ (root)`, then save.
3. After a minute or two, share `https://USERNAME.github.io/REPO/` with your teammate.

## Data layout
- `elimon`: name, spriteNote, description, types {0,1}, abilities {0,1,2} (ability IDs), stats {hp, sp, atk, def, spatk, spdef, spd}, learnset {key: {level, move (ID)}}, updatedAt
- `moves`: name, category, type, power, accuracy, cost, description, updatedAt
- `abilities`: name, description, updatedAt
- `items` (held items): name, description, updatedAt
- `effects` (status effects): name, description, updatedAt

Moves and abilities are linked by ID, so renaming one updates it everywhere. When exporting to Godot, look up each ID to get the name.

## Editing together
Changes save as you type. Different fields never overwrite each other. If you both edit the **same** field at once, the last save wins.
