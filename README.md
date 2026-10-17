# Esprit Events — gestion d'événements (React)

Application web de gestion d'événements : consultation de la liste, détail d'un événement, ajout, modification.

## Stack

- React 19 + Vite
- React Router (routes : liste, détail, ajout, modification, page 404)
- Axios pour les appels API
- Bootstrap 5 pour l'interface
- json-server comme API de test (`db.json`)

## Fonctionnalités

- Liste des événements avec carte (nom, description, prix, places, participants, « like »)
- Page de détail d'un événement (`/event/:id`)
- Ajout (`/add`) et modification (`/update/:id`) avec validation du formulaire
- Page 404

## Lancer le projet

```bash
npm install

# 1. API de test (port 3001)
npx json-server --watch db.json --port 3001

# 2. Application
npm run dev
```

L'application attend l'API sur `http://localhost:3001/events` (voir `src/service/api.js`).

## Structure

```
src/
├── Components/   # Events, EventCard, EventDetails, AddEvent, UpdateEvent, NavigationBar...
├── service/      # appels API (api.js)
├── router.jsx    # définition des routes
└── main.jsx
```

## Pistes d'amélioration

- Ajouter des captures d'écran dans ce README
- Tests (Vitest + React Testing Library)
- Déploiement (Vercel / Netlify)
