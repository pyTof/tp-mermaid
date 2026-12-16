# Échanges entre composants

## Question traitée et périmètre

Qui fait quoi, et dans quel ordre, lors d'une demande de réservation ?

Le scénario modélise une réponse de paiement **immédiate**. Abandon, expiration, réponse tardive et pannes sont hors de cette vue. Le Stockage est un service de persistance abstrait capable d'exécuter `creerSiDisponible` de façon atomique ; aucune requête SQL n'est représentée.

## Diagramme

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Navigateur
    participant A as API
    participant S as Stockage
    participant P as Paiement

    C->>N: choisit un logement et saisit les dates
    N->>A: demande de réservation (logement, arrivée, départ)
    A->>A: contrôler que le départ est après l'arrivée

    alt dates invalides
        A-->>N: erreur : dates à corriger
        N-->>C: message demandant une correction
    else dates valides
        A->>S: creerSiDisponible(logement, dates, montantCentimes)
        alt logement indisponible
            S-->>A: indisponible, rien créé
            A-->>N: refus : logement indisponible
            N-->>C: message d'indisponibilité
        else logement disponible
            S-->>A: réservation EN_ATTENTE créée, dates bloquées
            A->>P: demander le paiement (réservation, montantCentimes)
            alt paiement accepté
                P-->>A: paiement accepté
                A->>S: enregistrer paiement accepté et statut CONFIRMEE
                S-->>A: état enregistré
                A-->>N: réservation confirmée
                N-->>C: affichage de la confirmation
            else paiement refusé
                P-->>A: paiement refusé
                A->>S: enregistrer paiement refusé, statut REFUSEE, libérer les dates
                S-->>A: état enregistré
                A-->>N: paiement refusé
                N-->>C: message d'échec
            end
        end
    end
```

## Responsabilités et justification

Le **Client** exprime la demande et lit le résultat. Le **Navigateur** transmet la saisie à l'API et affiche les réponses ; il ne parle jamais directement au Stockage ni au prestataire de Paiement (R10). L'**API** orchestre : elle contrôle les dates, appelle `creerSiDisponible`, ne demande le paiement qu'après la création `EN_ATTENTE`, puis fait enregistrer le nouvel état. Le **Stockage** conserve les données et exécute le contrôle final de disponibilité et la création en une seule opération (R03). Le **Paiement** (prestataire) accepte ou refuse, sans rien décider sur la réservation elle-même.

Dans chaque branche de paiement, l'état est enregistré **avant** que le résultat soit communiqué au navigateur : le client ne voit jamais une confirmation qui n'existe pas encore en stockage.

Différence avec le flowchart : le flowchart montre les **décisions** du parcours, sans dire qui les prend. La séquence montre **qui envoie quel message à qui et dans quel ordre**, ce qui permet de vérifier les responsabilités (R10) et l'ordre création → paiement → persistance → affichage.

## Vérification

- Aucune flèche du Navigateur vers le Stockage ou vers le Paiement.
- Aucun message vers le Paiement dans les branches « dates invalides » et « logement indisponible ».
- Les trois `alt` sont fermés par `end`.
- Règles couvertes : R01, R02, R03, R04, R05, R10.

Environnement de rendu : voir le [README](../README.md).
