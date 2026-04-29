# Pockly by Nexora — Démo

Plateforme de commande en ligne pour restaurants.

## Déployer sur Vercel (5 minutes)

### Prérequis
- Un compte GitHub (gratuit) → https://github.com
- Un compte Vercel (gratuit) → https://vercel.com

### Étapes

**1. Créer un repo GitHub**
- Va sur https://github.com/new
- Nom : `pockly-demo`
- Clique "Create repository"

**2. Upload les fichiers**
- Sur la page du repo, clique "uploading an existing file"
- Glisse-dépose TOUT le contenu de ce dossier (pas le dossier lui-même, son contenu)
- Commit

**3. Déployer sur Vercel**
- Va sur https://vercel.com/new
- Connecte ton GitHub
- Sélectionne le repo `pockly-demo`
- Framework : Vite (auto-détecté)
- Clique "Deploy"
- En 60 secondes tu as un lien type `pockly-demo.vercel.app`

**4. Partager**
- Envoie le lien à tes collègues
- Ça marche sur téléphone, tablette et ordi

## Alternative : tester en local

```bash
npm install
npm run dev
```

Ouvre http://localhost:5173

## Structure
```
├── index.html          → Page d'entrée
├── package.json        → Dépendances (React + Vite)
├── vite.config.js      → Config build
└── src/
    ├── main.jsx        → Point d'entrée React
    └── App.jsx         → Toute l'application
```
