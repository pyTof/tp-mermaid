# Vérifications, cohérence et revue

## Questions de découverte

1. **Identifiant et libellé.** `A` est l'identifiant technique du nœud : il sert à écrire les flèches et n'est pas affiché. `Lire la demande` est le libellé, le texte visible dans le diagramme. On peut changer le libellé sans toucher aux flèches ; en revanche, renommer l'identifiant sur une seule ligne crée un nouveau nœud et casse le lien.
2. **Source et capture.** La source textuelle se modifie en quelques secondes et se versionne avec Git : `git diff` et la revue de PR montrent exactement la ligne changée. Une capture ne se corrige pas, ne se compare pas ligne à ligne et peut devenir obsolète sans qu'on le voie. Une capture peut seulement compléter la source, pour prouver un rendu à une date donnée.
3. **Erreur syntaxique et erreur métier.** Une erreur de syntaxe empêche le moteur Mermaid d'afficher le diagramme (exemple : accolade fermante oubliée dans `B{"Dates valides ?"`, extrait A). Une erreur métier produit un diagramme qui s'affiche mais contredit les règles (exemple : `EN_ATTENTE --> CONFIRMEE: paiement refuse`, extrait B, contraire à R05). Le moteur ne vérifie que la syntaxe, jamais le sens.

## Diagnostics et corrections

### A. Erreur de syntaxe

Code initial :

```text
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"
    B -->|Oui| C["Continuer"]
```

Diagnostic : la décision `B{"Dates valides ?"` n'a pas son accolade fermante `}`. Le moteur ne sait pas où se termine le nœud, le diagramme ne s'affiche pas.

Correction (on ajoute seulement le délimiteur, aucun nouveau contrôle métier) :

```mermaid
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"}
    B -->|Oui| C["Continuer"]
```

### B. Erreur métier malgré un rendu possible

Code initial (il s'affiche correctement) :

```text
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

Diagnostic : un paiement **refusé** mène à `CONFIRMEE`. C'est contraire à R04 (seule une réponse acceptée confirme) et à R05 (un refus mène à `REFUSEE` et libère les dates).

Correction du fragment :

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement accepte
    EN_ATTENTE --> REFUSEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    REFUSEE --> [*]
    TERMINEE --> [*]
```

Ce fragment corrigé ne couvre pas tout le cycle de vie : abandon (`ANNULEE`) et expiration (`EXPIREE`) manquent. Le cycle complet est dans le [diagramme d'états](03-etats.md).

### C. Multiplicité incorrecte

Code initial :

```text
classDiagram
    Client "0..*" --> "1" Reservation : effectue
```

Lecture en phrases : « un client effectue exactement une réservation » et « une réservation est effectuée par zéro à plusieurs clients ». Les deux phrases contredisent R09 : un client peut avoir plusieurs réservations, et une réservation a exactement un client. Les multiplicités sont inversées.

Correction :

```mermaid
classDiagram
    Client "1" --> "0..*" Reservation : effectue
```

## Scénarios de vérification

Ces scénarios sont une **préparation aux tests** : aucun site n'a été exécuté, ce ne sont pas des résultats de tests.

| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | R01 | Logement libre ; arrivée 15/03/2027, départ 10/03/2027 | Message demandant de corriger les dates ; aucune réservation en stockage ; aucun appel au prestataire de paiement | Parcours (V → Non), Séquence (alt dates invalides) |
| T02 | R01 | Logement libre ; arrivée et départ le 10/03/2027 | Même résultat que T01 : dates refusées car le départ n'est pas strictement après l'arrivée | Parcours, Séquence |
| T03 | R02 | Réservation existante `CONFIRMEE` sur le logement du 10 au 15/03/2027 ; demande du 12 au 14/03/2027 | Message d'indisponibilité ; aucune nouvelle réservation ; aucun appel au prestataire | Parcours (D → Non), Séquence (alt indisponible) |
| T04 | R03 | Logement libre ; dates valides 10 → 15/03/2027 ; paiement pas encore répondu | Une réservation créée avec statut `EN_ATTENTE` ; les dates sont bloquées (une autre demande sur ces dates est refusée) ; aucune confirmation affichée | Parcours, Séquence, États |
| T05 | R04 | Réservation `EN_ATTENTE` ; réponse de paiement acceptée | Statut `CONFIRMEE` en stockage avec un paiement au résultat `ACCEPTE` ; la confirmation s'affiche seulement après l'enregistrement | Parcours, Séquence, États |
| T06 | R05 | Réservation `EN_ATTENTE` ; réponse de paiement refusée | Statut `REFUSEE` ; paiement au résultat `REFUSE` ; dates libérées (une nouvelle demande sur ces dates est acceptée) ; message d'échec, pas de confirmation | Parcours, Séquence, États |
| T07 | R06 | Réservation `EN_ATTENTE` ; le client abandonne | Statut `ANNULEE` ; dates libérées ; aucun paiement demandé | États |
| T08 | R07 | Réservation `EN_ATTENTE` ; 15 minutes simulées sans réponse ni abandon | Statut `EXPIREE` ; dates libérées | États |
| T09 | R08 | Réservation `CONFIRMEE` ; fin du séjour atteinte | Statut `TERMINEE` ; la réservation reste consultable (non effacée) | États |
| T10 | R08 | Réservation `REFUSEE` ; événement « paiement accepté » ou appel à `confirmer()` | Transition refusée ; le statut reste `REFUSEE` | États, Classes (préconditions) |
| T11 | R04, R05 | Réservation `REFUSEE` ; le client tente un second paiement | Aucune seconde tentative sur cette réservation ; le client doit créer une nouvelle réservation | États, Classes (0..1 paiement) |
| T12 | R06 | Réservation `CONFIRMEE` ; le client tente d'abandonner | Hors périmètre : `annuler()` refusé, statut reste `CONFIRMEE` | États, Classes (préconditions) |

## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | Parcours (décision V et boucle de correction) ; Séquence (alt dates invalides) | T01, T02 |
| R02 | Parcours (D → Non) ; Séquence (alt logement indisponible) | T03 |
| R03 | Parcours (création `EN_ATTENTE`) ; Séquence (`creerSiDisponible`) ; États (état initial, tableau de blocage). Limite : l'atomicité est supposée, pas prouvée | T04 |
| R04 | Parcours (Acceptée) ; Séquence (alt paiement accepté) ; États ; Classes (`confirmer()`, `0..1` paiement) | T05, T11 |
| R05 | Parcours (Refusée) ; Séquence (alt paiement refusé, libération) ; États ; Classes (`refuser()`) | T06, T11 |
| R06 | États (`ANNULEE`) ; Classes (`annuler()`). Absent du parcours et de la séquence par choix de périmètre | T07, T12 |
| R07 | États (`EXPIREE`) ; Classes (`expirer()`). Délai simulé, absent du parcours et de la séquence | T08 |
| R08 | États (`TERMINEE`, absence de transitions sortantes) ; Classes (préconditions) | T09, T10 |
| R09 | Classes (trois associations et multiplicités) ; correction C | T11 (0..1 paiement) ; vérification par relecture des multiplicités |
| R10 | Séquence (cinq participants, aucune flèche Navigateur → Stockage ou Paiement) | Vérification par relecture de la séquence ; pas de scénario fonctionnel |

## Revue

Auto-revue (pas de binôme disponible dans le temps imparti), réalisée avec l'aide de Claude.

| Élément | Contenu |
| --- | --- |
| Emplacement | [01-parcours.md](01-parcours.md), décision « Logement disponible ? » puis action « Réservation créée EN_ATTENTE » |
| Observation | Deux formes séparées peuvent laisser croire que le contrôle et la création sont deux opérations distinctes, alors que R03 impose une opération unique `creerSiDisponible`. Un lecteur pourrait implémenter un « vérifier puis créer » non atomique. |
| Proposition | Mentionner `creerSiDisponible` dans la décision et expliquer dans le texte que les deux formes représentent une seule opération. |
| Décision | Retenue : le libellé de la décision et le paragraphe « Lecture et justification » ont été modifiés. On garde deux formes car il faut montrer les deux issues. |
| Nouvelle vérification | Les quatre chemins clients ont été relus ; la séquence montre bien un seul appel `creerSiDisponible`. |

## Aides utilisées

- Documentation officielle Mermaid (flowchart, sequenceDiagram, stateDiagram, classDiagram) et sujet du TP.
- **IA : Claude (Anthropic).** Comme convenu avec la classe, je signale que Claude a rédigé les quatre diagrammes, les textes d'explication, les réponses aux questions, les corrections A, B et C, les scénarios, la matrice de traçabilité et l'auto-revue. Mon travail : mise en place du dépôt, de l'issue et de la branche ; intégration des fichiers ; vérification du rendu sur GitHub ; commits et PR.
