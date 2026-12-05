# biblioEST — Gestion de bibliothèque universitaire

Application web de gestion d’une bibliothèque universitaire de l’EST USMBA. Elle propose deux espaces selon le rôle connecté : **Étudiant** et **Gérant de bibliothèque**.

## Fonctionnalités principales

### Espace Étudiant
- Consulter le catalogue des ouvrages et leurs disponibilités.
- Rechercher un ouvrage par titre, auteur, ISBN, rayon ou catégorie.
- Filtrer les ouvrages par catégorie et disponibilité.
- Réserver un ouvrage disponible, dans la limite de trois prêts/réservations actifs.
- Consulter ses emprunts, réservations et notifications.
- Annuler une réservation lorsqu’elle est encore en attente.
- Consulter les détails d’un ouvrage et sa carte étudiant avec QR code.

### Espace Gérant
- Consulter le tableau de bord et les indicateurs de la bibliothèque.
- Consulter et rechercher les ouvrages.
- Ajouter un ouvrage ou une catégorie.
- Suivre les réservations et confirmer la remise physique d’un ouvrage.
- Traiter les emprunts et les retours depuis la station dédiée.
- Scanner les QR codes avec une caméra ou saisir les codes manuellement.
- Contrôler l’état d’un ouvrage retourné : bon, endommagé ou perdu.
- Consulter les retards, leur niveau de gravité et signaler un dossier à l’administrateur.
- Consulter les profils étudiants.

## Diagrammes d’activité

Les deux diagrammes d’activité UML (représentés avec Mermaid) sont disponibles dans :

- [Diagrammes d’activité — Étudiant et Gérant](docs/diagrammes-activite.md)

## Technologies utilisées

- **Frontend :** React 19, TypeScript, Vite et Tailwind CSS.
- **Backend :** Node.js, Express et TypeScript (via `tsx`).
- **QR codes :** `qrcode` pour la génération et `jsqr` pour la lecture.
- **Icônes et animations :** Lucide React et Motion.
- **Données de démonstration :** données initiales dans `src/data/mockData.ts`.

## Prérequis

- Node.js compatible avec les versions des dépendances du projet.
- npm ou Bun.

## Installation et lancement

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/mohammedrabouh/bibliotheque.git
   cd bibliotheque
   ```

2. Installer les dépendances :

   ```bash
   npm install
   ```

3. Créer le fichier d’environnement à partir du modèle :

   ```bash
   cp .env.example .env
   ```

4. Démarrer le serveur de développement :

   ```bash
   npm run dev
   ```

L’application est normalement accessible sur [http://localhost:3000](http://localhost:3000). Le port par défaut est défini dans `server.ts` et peut être remplacé par la variable `PORT`.

## Scripts disponibles

| Commande | Description |
| --- | --- |
| `npm run dev` | Lance Express et Vite en mode développement. |
| `npm run build` | Génère la version de production du frontend. |
| `npm run preview` | Lance l’aperçu Vite du build. |
| `npm run lint` | Vérifie les types TypeScript avec `tsc --noEmit`. |
| `npm run clean` | Supprime les artefacts de build indiqués dans le script. |

## Authentification et sécurité

- L’application demande une connexion avant d’afficher un espace utilisateur.
- Le rôle du compte détermine l’espace affiché : étudiant ou gérant.
- Le backend expose des routes d’authentification pour la connexion, la vérification de session et la déconnexion.
- Le serveur applique une limitation des tentatives de connexion échouées.
- Les mots de passe et leurs empreintes ne doivent pas être ajoutés à la documentation ni partagés publiquement.
- Le mode local de démonstration du frontend est un mécanisme de secours et ne doit pas être considéré comme adapté à une mise en production.

## Structure du projet

```text
.
├── server.ts
├── src/
│   ├── components/
│   │   ├── MandatorySessionLogin.tsx
│   │   ├── StudentPortal.tsx
│   │   ├── ManagerDashboard.tsx
│   │   └── BorrowReturnStation.tsx
│   ├── context/
│   │   └── LibraryContext.tsx
│   ├── data/
│   │   └── mockData.ts
│   ├── services/
│   │   └── authService.ts
│   ├── types/
│   │   └── index.ts
│   └── utils/
├── docs/
│   └── diagrammes-activite.md
├── index.html
├── package.json
└── vite.config.ts
```

## Notes

- Les données métier du frontend sont actuellement initialisées à partir de données de démonstration et conservées dans le stockage local du navigateur via le contexte de l’application.
- Les sessions actives du backend sont conservées en mémoire du processus serveur ; elles sont donc réinitialisées lors du redémarrage du serveur.
- Pour un déploiement réel, prévoir notamment une base de données persistante, une gestion robuste des secrets et une stratégie de stockage de mots de passe adaptée à la production.
