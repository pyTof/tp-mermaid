# Cycle de vie d'une réservation

## Objet suivi et périmètre

Le diagramme suit **une seule réservation**, de sa création `EN_ATTENTE` jusqu'à son issue. La saisie et le contrôle des dates se passent avant la création ; ils ne figurent donc pas ici (voir le [parcours](01-parcours.md)).

## Diagramme

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: creerSiDisponible réussie
    EN_ATTENTE --> CONFIRMEE: paiement accepté
    EN_ATTENTE --> REFUSEE: paiement refusé
    EN_ATTENTE --> ANNULEE: abandon du client
    EN_ATTENTE --> EXPIREE: 15 minutes sans issue
    CONFIRMEE --> TERMINEE: fin du séjour
    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

Les quatre états `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE` n'ont aucune transition sortante (R08). `CONFIRMEE` n'en a qu'une, vers `TERMINEE` : l'annulation d'une réservation confirmée est hors périmètre.

## Blocage et libération des dates

| État | Dates du logement | Règle |
| --- | --- | --- |
| `EN_ATTENTE` | bloquées provisoirement | R03 |
| `CONFIRMEE` | bloquées (réservation ferme) | R04 |
| `REFUSEE` | libérées au passage dans l'état | R05 |
| `ANNULEE` | libérées au passage dans l'état | R06 |
| `EXPIREE` | libérées au passage dans l'état | R07 |
| `TERMINEE` | séjour passé, plus rien à bloquer | R08 |

Un état final ne signifie pas que la réservation est effacée : elle reste conservée dans le stockage avec son statut, ce qui permet de garder l'historique.

## Réponses aux questions

**Pourquoi « Vérifier les dates » n'est-il pas un état ?** C'est une activité ponctuelle de l'API, réalisée avant que la réservation existe. Un état décrit une situation durable d'un objet entre deux événements ; or tant que les dates ne sont pas validées, il n'y a aucune réservation à suivre.

**Peut-on représenter une demande invalide par une réservation `REFUSEE` ?** Non. R01 et R02 disent explicitement qu'aucune réservation n'est créée dans ces cas. `REFUSEE` est réservé à une réservation qui existait en `EN_ATTENTE` et dont le paiement a été refusé (R05). Mélanger les deux fausserait l'historique et les statistiques.

**Que se passe-t-il si le client veut réessayer après un refus ?** La réservation refusée reste `REFUSEE` (aucune transition sortante) et ses dates sont libérées. Le client doit faire une nouvelle demande, qui crée une **nouvelle** réservation avec sa propre tentative de paiement (R04, R05) — à condition que le logement soit toujours disponible.

## Vérification

Règles couvertes : R03, R04, R05, R06, R07, R08. Environnement de rendu : voir le [README](../README.md).
