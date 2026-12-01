# Cohérence des données

- Définir les invariants, données possédées et source de vérité selon les contrats
  du projet. Préciser portée (entité, tenant, ensemble de collections), cohérence
  immédiate ou différée et points où l'état est observable.
- Placer représentations de stockage et conversions selon l'architecture retenue ;
  avec des ports/adapters, garder les détails du moteur dans l'adapter.
- Définir le comportement en cas de concurrence, mise à jour partielle ou conflit.
- Expliciter la cohérence entre écriture durable et publication d’un message. Choisir un mécanisme adapté au besoin et aux capacités disponibles plutôt qu’un pattern systématique.
- Prévoir les migrations et reprises nécessaires selon la stratégie de déploiement et de compatibilité du projet. Vérifier la coexistence des versions et le déploiement progressif lorsqu’ils sont supportés, sans les imposer à un arrêt coordonné.
- Distinguer retour arrière du code, réversibilité des données et effets externes irréversibles.

## Représentations et transactions effectives

Suivre les valeurs acceptées de la validation à la relecture : normalisation,
identifiants, précision numérique, dates et unités. Deux représentations
acceptées de la même identité doivent produire les mêmes recherches et effets.
Une conversion vers float ou un type plus étroit peut perdre une information
sans erreur apparente. Cibler les frontières du contrat et leurs conséquences.

Déterminer quelles écritures partagent réellement transaction, connexion ou
session, avec les contraintes et l'isolation du moteur/configuration retenus.
Vérifier portée, commit, visibilité, rollback et comportement après conflit.
Un contexte nommé transaction ne couvre pas automatiquement une seconde
connexion, un appel externe ou une écriture effectuée après sa sortie.
Choisir contraintes, opérations atomiques, écritures conditionnelles, verrous
ou transactions selon l'invariant ; aucun mécanisme systématique n'est requis.

## Identité métier et historique

Pour un garde ou une recherche sur des enregistrements liés ou historiques,
comparer le prédicat à l’identité exacte protégée. Vérifier chaque dimension
utile : tenant ou système, entité, identifiant externe, type et statut, selon le
contrat métier. Un enregistrement périmé qui partage seulement une partie de la
clé ne doit pas bloquer une opération indépendante. Distinguer l’historique qui
doit réellement bloquer de celui qui n’est plus propriétaire de la réservation.

## Cycle de vie des réservations et de l’unicité

Si le changement introduit ou modifie unicité, claims, verrous, réservations,
idempotence ou écritures multiples, examiner les transitions applicables :
création, modification ou remplacement, rejeu, changement de propriétaire,
désactivation ou archivage, suppression et nettoyage. Pour chacune, vérifier
l’invariant après succès, refus de validation, échec de persistance, retry et
interruption du processus. Ne pas se limiter à modifier une entité préexistante.

Rechercher les entités partielles, identifiants consommés à tort, réservations
périmées ou orphelines, références incohérentes et libérations prématurées. Lors d’un remplacement de propriétaire, un nettoyage
ancien ne doit pas supprimer une réservation désormais possédée par un autre. Une
réponse d’erreur correcte ne suffit pas si l’opération a laissé des mutations
partielles incompatibles avec le contrat.

## Entrelacements concurrents

Pour plusieurs écritures, collections, appels de repository ou effets externes,
énumérer les entrelacements qui peuvent violer l’invariant : création/création,
modification/modification, modification/suppression et panne entre deux effets.
Examiner lecture/modification/écriture et décisions sur état périmé : une
transaction apparente ou un contrôle avant écriture ne suffit pas à empêcher
une mise à jour perdue ou deux décisions conjointement invalides. Distinguer
conflit attendu et erreur ignorée ; vérifier que le perdant n'a pas d'effet résiduel.
Si l’invariant est global, inclure les opérations entre sous-types ou collections.
Suivre les gagnants et les perdants jusqu’à leur fin, puis vérifier l’état durable
complet selon les [assertions de test attendues](testing.md#cohérence-durable-et-concurrence).
Ne pas imposer ces scénarios à un changement sans invariant concurrent concerné.

## Résultats ambigus et rejeux

Après envoi d'une écriture, l'absence de réponse certaine peut laisser un résultat
inconnu alors que le commit a déjà été réalisé : expiration de délai, déconnexion
ou perte de réponse. Identifier l'opération de manière stable selon sa portée,
puis vérifier comment un rejeu reconnaît succès, échec ou état partiel sans
appliquer un second effet ni supprimer un effet légitime.
Distinguer nouvelle opération de contenu identique et reprise de la même
opération. Examiner enregistrement du résultat et effets associés ensemble.

Entre commit et publication, énumérer les coupures et suivre la reprise réelle ;
une promesse implicite d'un scanner ou d'une transaction externe ne suffit pas.
Un effet externe peut exiger compensation ou réconciliation, sans rollback
possible de cet effet par la transaction locale. Voir [messaging](messaging.md)
et [résilience](resilience.md) pour les contrôles complémentaires.

## Convergence, migrations et réparation

Si la cohérence est différée, préciser source de vérité, données dérivées,
états transitoires admis et mécanisme de convergence. Examiner livraison en
retard, rejeu ou panne du mécanisme selon les garanties promises. Après reprise,
les données doivent converger sans écraser une version plus récente. Ne pas
imposer une mise à jour synchrone si le contrat autorise explicitement le retard.

Pour migrations et réparations concernées, partir de données déjà présentes :
conversion, reprise après interruption et réexécution selon le plan annoncé.
Si la stratégie du projet prévoit un déploiement progressif ou la coexistence
de lecteurs/écrivains de plusieurs versions, vérifier leur compatibilité avec
ces données. Un arrêt coordonné ne dispense pas de vérifier les données
existantes, sans exiger une coexistence qui n’est pas supportée. Vérifier les
invariants après migration et les risques de réinterprétation ou double
transformation. Distinguer retour arrière du code et réversibilité effective
des données ; ne pas imposer migration en ligne ou rollback automatique à un
arrêt coordonné.

## Preuves attendues

Relier chaque invariant à son scénario, au moteur et à la configuration exercés.
Identifier les fenêtres de panne, les garanties transactionnelles réelles et
les scénarios de reprise. Relire l'état durable complet des opérations abouties
ou refusées ; un nombre de succès, une exception ou une suite verte ne suffit pas.

Distinguer raisonnement sur le code, ordonnancement déterministe de requêtes,
test concurrent réel et simulation de fournisseur. Une simulation peut prouver
la logique ; elle ne valide pas l'isolation ou les contraintes d'un moteur
absent. Une preuve indispensable inaccessible bloque sa garantie, sans invalider
les garanties indépendantes démontrées ni masquer un défaut directement établi.
