# Diagrammes d’activité — biblioEST

Ces diagrammes décrivent les deux profils fonctionnels de l’application : **Étudiant** et **Gérant de bibliothèque**. Ils sont basés sur les écrans et les traitements présents dans `src/App.tsx`, `StudentPortal.tsx`, `ManagerDashboard.tsx`, `BorrowReturnStation.tsx` et `LibraryContext.tsx`.

## 1. Profil Étudiant

L’étudiant se connecte, consulte le catalogue, recherche un ouvrage et vérifie sa disponibilité. Il peut réserver un ouvrage disponible dans la limite de trois prêts/réservations actifs ou réservés. Il suit ensuite ses demandes et ses notifications, et peut annuler une réservation tant qu’elle n’a pas été transformée en emprunt effectif. Le retrait physique est confirmé par le gérant au comptoir.

```mermaid
flowchart TD
    A([Début]) --> B[Ouvrir biblioEST]
    B --> C[Saisir e-mail et mot de passe]
    C --> D{Identifiants valides ?}
    D -- Non --> E[Afficher un message d'erreur]
    E --> C
    D -- Oui --> F{Rôle de l'utilisateur ?}
    F -- Étudiant --> G[Afficher l'espace Étudiant]
    G --> H[Consulter le catalogue]
    H --> I[Rechercher / filtrer un ouvrage]
    I --> J[Afficher les détails et la disponibilité]
    J --> K{Ouvrage disponible ?}
    K -- Non --> L[Afficher indisponible]
    L --> H
    K -- Oui --> M{Moins de 3 prêts ou réservations actifs ?}
    M -- Non --> N[Informer : limite atteinte]
    N --> H
    M -- Oui --> O[Confirmer la réservation]
    O --> P{Réservation acceptée ?}
    P -- Non --> Q[Afficher le motif du refus]
    Q --> H
    P -- Oui --> R[Enregistrer la réservation]
    R --> S[Mettre à jour le suivi et les notifications]
    S --> T{Action de l'étudiant}
    T -- Consulter --> U[Voir Mes emprunts et réservations]
    T -- Notifications --> V[Consulter / lire les notifications]
    T -- Annuler --> W{Réservation encore annulable ?}
    W -- Oui --> X[Annuler et remettre l'exemplaire disponible]
    W -- Non --> Y[Conserver l'emprunt en cours]
    X --> H
    U --> Z[Se déconnecter]
    V --> Z
    Y --> Z
    Z --> AA([Fin])
    F -- Gérant --> AB[Afficher le tableau de bord Gérant]
    AB --> AC([Fin du parcours Étudiant])
```

## 2. Profil Gérant de bibliothèque

Le gérant accède à un tableau de bord qui présente les indicateurs de la bibliothèque. Il peut consulter le catalogue et les dossiers étudiants, ajouter des ouvrages ou des catégories, traiter les réservations et gérer les emprunts et retours physiques. Le poste de prêt/retour permet le scan des QR codes ou la saisie manuelle des codes.

```mermaid
flowchart TD
    A([Début]) --> B[Ouvrir biblioEST]
    B --> C[Saisir e-mail et mot de passe]
    C --> D{Identifiants valides ?}
    D -- Non --> E[Afficher une erreur]
    E --> C
    D -- Oui --> F{Rôle = Gérant ?}
    F -- Non --> G[Afficher l'espace Étudiant]
    G --> H([Fin du parcours Gérant])
    F -- Oui --> I[Afficher le tableau de bord]
    I --> J[Consulter les indicateurs et alertes]
    J --> K{Opération choisie}
    K -- Catalogue --> L[Consulter / rechercher les ouvrages]
    L --> M{Ajouter un ouvrage ou une catégorie ?}
    M -- Oui --> N[Saisir et valider les informations]
    N --> O[Enregistrer dans le catalogue]
    M -- Non --> I
    O --> I
    K -- Réservations --> P[Afficher les réservations en attente]
    P --> Q{Confirmer la remise physique ?}
    Q -- Oui --> R[Vérifier l'étudiant et l'ouvrage]
    R --> S[Confirmer la remise et activer l'emprunt]
    S --> I
    Q -- Non --> T[Annuler la réservation si nécessaire]
    T --> I
    K -- Prêt / Retour --> U[Ouvrir la station de scan]
    U --> V{Choisir le mode}
    V -- Emprunt --> W[Scanner ou saisir le code du livre]
    W --> X[Scanner ou saisir la carte étudiant]
    X --> Y{Données et opération valides ?}
    Y -- Non --> Z[Afficher une erreur et permettre une nouvelle saisie]
    Z --> U
    Y -- Oui --> AA[Enregistrer la remise physique]
    AA --> I
    V -- Retour --> AB[Scanner ou saisir le code du livre]
    AB --> AC[Scanner ou saisir la carte étudiant]
    AC --> AD[Vérifier l'emprunt correspondant]
    AD --> AE{Retour reconnu ?}
    AE -- Non --> Z
    AE -- Oui --> AF[Contrôler l'état de l'ouvrage]
    AF --> AG{État du livre}
    AG -- Bon --> AH[Clôturer le prêt et remettre en disponibilité]
    AG -- Endommagé --> AI[Enregistrer le retour et marquer l'exemplaire indisponible]
    AG -- Perdu --> AJ[Enregistrer le statut perdu]
    AH --> I
    AI --> I
    AJ --> I
    K -- Retards --> AK[Consulter les retards et leur niveau]
    AK --> AL[Signaler le dossier à l'administrateur si nécessaire]
    AL --> I
    K -- Étudiants --> AM[Consulter les profils étudiants]
    AM --> I
    K -- Déconnexion --> AN[Fermer la session]
    AN --> AO([Fin])
```

## Remarques de lecture

- Les deux profils partagent l’écran de connexion, puis l’application dirige l’utilisateur selon son rôle (`student` ou `manager`).
- L’étudiant consulte le catalogue et effectue une réservation ; la remise physique du livre est traitée par le gérant.
- Le gérant dispose des opérations de gestion et de suivi, tandis que les opérations de modification/suppression générales du catalogue ne sont pas présentées comme des fonctions disponibles dans le tableau de bord.
- Les diagrammes représentent le fonctionnement applicatif observé dans le code actuel. Ils ne décrivent pas des services externes non implémentés.
