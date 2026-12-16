# Parcours de réservation

## Question traitée et périmètre

Quelles décisions mènent, ou non, à une réservation confirmée ?

Cette vue décrit **uniquement le parcours interactif avec une réponse de paiement immédiate**. L'abandon par le client (R06) et l'expiration au bout de 15 minutes (R07) ne figurent pas ici : ils sont traités dans le [diagramme d'états](03-etats.md).

## Diagramme

```mermaid
flowchart TD
    S["Le client choisit un logement et saisit les dates"] --> V{"Départ strictement après l'arrivée ?"}
    V -->|Non| C["Message : corriger les dates<br/>aucune réservation, aucun paiement"]
    C --> S
    V -->|Oui| D{"Logement disponible ?<br/>contrôle final dans creerSiDisponible"}
    D -->|Non| I["Demande refusée : logement indisponible<br/>aucune réservation, aucun paiement"]
    D -->|Oui| R["Réservation créée EN_ATTENTE<br/>dates bloquées provisoirement"]
    R --> P["Tentative de paiement unique"]
    P --> Q{"Réponse du paiement ?"}
    Q -->|Acceptée| OK["Réservation CONFIRMEE"]
    OK --> AFF["Affichage de la confirmation"]
    Q -->|Refusée| KO["Réservation REFUSEE<br/>dates libérées"]
    KO --> MSG["Message d'échec<br/>un nouvel essai exige une nouvelle réservation"]
```

## Lecture et justification

- Une confirmation prématurée est impossible : le seul chemin vers « Réservation CONFIRMEE » passe par la création `EN_ATTENTE` **puis** par la sortie « Acceptée » de la réponse de paiement.
- Les dates invalides (R01) renvoient vers la saisie, sans créer de réservation ni de paiement.
- L'indisponibilité (R02) se termine avant toute création et avant tout paiement.
- La décision « Logement disponible ? » et la création `EN_ATTENTE` correspondent à une seule opération métier `creerSiDisponible` (R03) ; le diagramme les sépare seulement pour montrer les deux issues.
- Le refus (R05) passe la réservation à `REFUSEE`, libère les dates et ne mène à aucune confirmation ; un nouvel essai repart d'une nouvelle réservation.
- Règles couvertes : R01, R02, R03, R04, R05 (et R08/R06/R07 dans le diagramme d'états).

## Vérification

Chemins relus à la main :

| Client | Chemin suivi | Fin |
| --- | --- | --- |
| Dates invalides | S → V (Non) → C → S | retour à la saisie, rien créé |
| Dates indisponibles | S → V (Oui) → D (Non) → I | refus, rien créé, pas de paiement |
| Paiement accepté | S → V → D (Oui) → R → P → Q (Acceptée) → OK → AFF | confirmation affichée |
| Paiement refusé | S → V → D (Oui) → R → P → Q (Refusée) → KO → MSG | REFUSEE, dates libérées |

On ne peut pas atteindre « confirmation » depuis un refus : aucune flèche ne part de `KO` ou `MSG` vers `OK`.

Environnement de rendu : voir le [README](../README.md).
