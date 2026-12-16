# Modèle métier

## Question traitée et périmètre

Quels objets métier existent, quelles données portent-ils et comment sont-ils reliés ?

Ce diagramme ne contient ni l'API, ni le navigateur, ni la base : ce n'est pas un schéma relationnel. Il est à un autre niveau d'abstraction que la [séquence](02-sequence.md).

## Diagramme

```mermaid
classDiagram
    class Client {
        +String identifiant
        +String nom
        +String email
    }
    class Logement {
        +String identifiant
        +String nom
        +String adresse
        +int capacite
    }
    class Reservation {
        +String identifiant
        +Date dateArrivee
        +Date dateDepart
        +StatutReservation statut
        +int montantCentimes
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }
    class Paiement {
        +String identifiant
        +int montantCentimes
        +ResultatPaiement resultat
    }
    class StatutReservation {
        <<enumeration>>
        EN_ATTENTE
        CONFIRMEE
        REFUSEE
        ANNULEE
        EXPIREE
        TERMINEE
    }
    class ResultatPaiement {
        <<enumeration>>
        ACCEPTE
        REFUSE
    }
    Client "1" --> "0..*" Reservation : effectue
    Reservation "0..*" --> "1" Logement : porte sur
    Reservation "1" --> "0..1" Paiement : donne lieu à
```

Les deux énumérations précisent les valeurs possibles de `statut` et de `resultat`.

## Lecture des multiplicités

| Association | Dans un sens | Dans l'autre sens |
| --- | --- | --- |
| Client – Reservation | Un client effectue zéro à plusieurs réservations. | Une réservation est effectuée par exactement un client. |
| Reservation – Logement | Une réservation porte sur exactement un logement. | Un logement a zéro à plusieurs réservations. |
| Reservation – Paiement | Une réservation a zéro ou une tentative de paiement. | Une tentative de paiement appartient à exactement une réservation. |

## Préconditions des méthodes

| Méthode | Précondition | Effet |
| --- | --- | --- |
| `confirmer()` | statut = `EN_ATTENTE` et paiement associé avec résultat `ACCEPTE` | statut → `CONFIRMEE`, dates restent bloquées |
| `refuser()` | statut = `EN_ATTENTE` et paiement associé avec résultat `REFUSE` | statut → `REFUSEE`, dates libérées |
| `annuler()` | statut = `EN_ATTENTE` (abandon du client) | statut → `ANNULEE`, dates libérées |
| `expirer()` | statut = `EN_ATTENTE` et 15 minutes écoulées sans issue | statut → `EXPIREE`, dates libérées |
| `terminer()` | statut = `CONFIRMEE` et date de fin du séjour atteinte | statut → `TERMINEE` |

Dans tous les autres cas, l'appel doit être refusé et le statut reste inchangé : la présence d'une méthode ne veut pas dire qu'elle est toujours autorisée.

## Justifications et limites

**Statut de réservation et résultat de paiement sont deux choses différentes.** Le résultat (`ACCEPTE`/`REFUSE`) est la réponse du prestataire à une tentative de paiement. Le statut décrit le cycle de vie complet de la réservation, avec des états qui n'ont rien à voir avec le paiement : `ANNULEE`, `EXPIREE`, `TERMINEE`. Une réservation `EN_ATTENTE` n'a même pas encore de résultat de paiement. Les fusionner rendrait impossible de représenter ces cas.

**Une association n'est pas automatiquement une composition.** Une composition signifie que la partie n'existe pas sans le tout et disparaît avec lui. Ici, un client ou un logement existent indépendamment de leurs réservations, et une réservation terminée est conservée pour l'historique. Rien dans le contrat n'impose une suppression en cascade ; une association simple est donc le choix le plus prudent. On pourrait discuter d'une composition entre `Reservation` et `Paiement`, mais le contrat ne le demande pas.

Limite : les attributs `nom`, `email`, `adresse` et `capacite` sont des propositions ; le contrat n'en impose pas le détail.
