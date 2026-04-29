# PilotageRH — Local

Application RH **offline-first** pour PME camerounaise (CCNC + CNPS + IRPP).
Mono-poste par défaut, mode réseau d'entreprise prévu pour plus tard.

## Stack

- Electron 33 + React 18 + TypeScript
- SQLite (better-sqlite3) embarqué
- TailwindCSS + shadcn-style UI
- electron-builder → installeur en un clic (.AppImage / .exe / .dmg)

## Démarrage

```bash
npm install
npm run dev
```

Au premier lancement : `admin / admin`.

## Build de l'installeur

```bash
npm run package:linux   # AppImage + .deb
npm run package:win     # NSIS .exe
npm run package:mac     # .dmg
```

Les binaires se retrouvent dans `release/`.

## Documentation pédagogique

Voir `notes/` — une note par évolution majeure.
# Site_vitrine_Inov
