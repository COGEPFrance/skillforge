# Sélection et ordre des revues

Appliquer d’abord la [méthode commune](../references/review-method.md) pour
résoudre le dépôt, les sources applicables et, pour une PR, la comparaison
complète depuis le merge-base. Les skills spécialisés la chargent aussi
lorsqu’ils sont invoqués seuls.

Avant l’exécution, enregistrer le périmètre, la révision, la liste ordonnée des
agents sélectionnés et, le cas échéant, la phase active. L’ordre des phases
reste libre selon [production-sequences.md](production-sequences.md). Une revue
de phase ne demande pas de produire les artefacts d’une autre phase avant de
pouvoir passer. Motiver les revues omises parce qu’elles sont hors périmètre ;
ne pas omettre une revue applicable pour éviter un blocage.

## Revues intermédiaires

Suivre les binômes de [feature-implementation.md](feature-implementation.md). Ces validations portent sur le composant et les preuves disponibles ; les garanties comportementales non vérifiées restent réservées à la phase finale.

## Ordre de référence des revues finales applicables

1. Architecture.
2. Qualité locale du code.
3. Lib, modèles, ports, use cases, adapters et intégration, dans l’ordre des composants modifiés ; rejouer les revues intermédiaires si leur portée ou leurs preuves ont changé.
4. Configuration.
5. Pertinence et fiabilité des tests.
6. Messages.
7. Cohérence des données.
8. Résilience et reprise après crash.
9. Observabilité.
10. Sécurité.
11. Compatibilité.
12. Performance.
13. Documentation, après sa production.
14. Delivery, après sa préparation.

Cet ordre est le parcours par défaut. Le workflow du besoin peut enregistrer un
ordre différent si les dépendances de validation le nécessitent, avant exécution.
Dans un parcours de production, le passage à l’étape suivante suit la
[boucle de correction et de reprise](correction-loop.md) et exige que les
validations applicables aient obtenu `PASS`.

## Revue ponctuelle d’une PR

Sur la révision examinée, mener toutes les revues applicables au périmètre
demandé. Après un `FAIL` ou un `BLOCKED`, poursuivre les contrôles qui restent
indépendants de l’échec ou du prérequis manquant. Indiquer les contrôles que
cette dépendance empêche et ce qui permettrait de les reprendre.

Consolider les résultats des revues sélectionnées avant de publier, selon le
[format commun](review-result.md).

Ce document décrit un protocole d’orchestration ; il ne lance pas d’agents et ne constitue pas un moteur d’exécution.
