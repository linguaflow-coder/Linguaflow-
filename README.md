# LinguaFlow 🌍

Application mobile d'apprentissage des langues avec tutrice IA intégrée.

## Stack technique
- **React + Vite** — interface mobile-first
- **Vercel Functions** — backend sécurisé (cache la clé API Anthropic)
- **PWA** — installable sur iOS et Android sans app store

---

## Démarrage local

```bash
# 1. Installer les dépendances
npm install

# 2. Créer le fichier d'environnement
cp .env.example .env.local
# Puis renseigner ta clé API dans .env.local

# 3. Lancer le serveur de développement
npm run dev
```

L'app sera disponible sur http://localhost:5173

---

## Variables d'environnement

Crée un fichier `.env.local` à la racine :

```
ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxxxxx
```

⚠️ Ne jamais commiter ce fichier. Il est déjà dans `.gitignore`.

---

## Déploiement sur Vercel

### Étape 1 — Pousser sur GitHub
```bash
git init
git add .
git commit -m "Initial commit — LinguaFlow"
git remote add origin https://github.com/TON_USERNAME/linguaflow.git
git push -u origin main
```

### Étape 2 — Connecter à Vercel
1. Va sur [vercel.com](https://vercel.com) → "New Project"
2. Importe ton repo GitHub
3. Dans **Settings > Environment Variables**, ajoute :
   - `ANTHROPIC_API_KEY` = ta clé API Anthropic

### Étape 3 — Déployer
Vercel détecte automatiquement Vite et déploie en 2 minutes.

Tu obtiens une URL publique : `linguaflow.vercel.app`

---

## Architecture

```
linguaflow/
├── api/
│   └── chat.js          ← Backend sécurisé (Vercel Function)
├── src/
│   ├── components/
│   │   └── BottomNav.jsx
│   ├── pages/
│   │   ├── HomeScreen.jsx
│   │   ├── LessonScreen.jsx
│   │   ├── ChatScreen.jsx
│   │   ├── QuizScreen.jsx
│   │   └── ProfileScreen.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── vite.config.js
└── package.json
```

---

## Idées pour la suite
- [ ] Authentification utilisateur (Supabase Auth)
- [ ] Sauvegarde de la progression en base de données
- [ ] Plus de langues (créole haïtien, portugais, français...)
- [ ] Synthèse vocale pour les dialogues
- [ ] Mode hors-ligne avec service worker
