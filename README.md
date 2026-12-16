# Bibi Séjours — Documentation de réservation

Auteur : Brice LABEJOF.

> Note : une grande partie de cette documentation a été rédigée avec l'aide d'une IA (Claude), comme convenu avec la classe. Le détail est indiqué dans la section « Aides utilisées » de [05-verification.md](docs/05-verification.md).

## Objectif

Documenter le fonctionnement de la réservation du site fictif **Bibi Séjours** (locations saisonnières en Martinique) pour qu'un développeur sache quand une réservation est réellement confirmée et qu'un testeur sache quels cas vérifier. La documentation s'appuie sur le contrat métier R01 à R10 du sujet.

## Navigation

- [Parcours](docs/01-parcours.md) — flowchart : décisions du parcours interactif
- [Séquence](docs/02-sequence.md) — sequenceDiagram : échanges entre Client, Navigateur, API, Stockage et Paiement
- [États](docs/03-etats.md) — stateDiagram-v2 : cycle de vie d'une réservation
- [Classes](docs/04-classes.md) — classDiagram : modèle objet métier
- [Vérifications et revue](docs/05-verification.md) — corrections, scénarios de test, traçabilité, revue

## Limites du modèle

- Données fictives ; aucun site développé, aucun paiement réel.
- Montant en centimes d'euro, fourni par le système (calcul tarifaire hors périmètre).
- Événements traités l'un après l'autre : pas de réponse tardive de paiement, de panne, de remboursement ni de compte utilisateur.
- Le délai d'expiration de 15 minutes est simulé.
- L'annulation d'une réservation confirmée est hors périmètre.
- Les diagrammes ne prouvent pas l'absence de doubles réservations dans une vraie base de données : l'atomicité de `creerSiDisponible` devra être garantie par l'implémentation.

## Environnement de rendu

Outil : aperçu Markdown intégré de VS Code (`Ctrl+Shift+V`) — version : à compléter (Aide > À propos).

Plateforme cible : GitHub (rendu Mermaid natif des fichiers `.md`) — date de vérification : à compléter après ouverture des fichiers sur GitHub.

## État du travail

Les quatre diagrammes principaux et la partie vérification sont rédigés. Les scénarios sont des spécifications de tests, non des résultats de tests exécutés.
