# Campagne d’architecture du 26 novembre 2026

Preuve historique associée à la [PR #10](https://github.com/COGEPFrance/skillforge/pull/10),
archivée le 1er décembre 2026 depuis les artefacts locaux originaux.
Le [manifeste](manifest.json) conserve les sept manifestes d’essai, leurs comparaisons,
les évaluations des critères et les empreintes des fichiers sources, dont les
rapports bruts restés locaux. Les identifiants historiques sont conservés sans
les remplacer par ceux des dépôts actuels.

## Identité du contenu et de l’exécution

- Campagne : `2026-11-26-architecture-o48tuz30` ; chaque `run_id` est dans le manifeste.
- HEAD du catalogue enregistré : `d8bce8444fcfd890a54ea2cac88b555dcbc09faf`.
  Le catalogue avait des modifications non committées : son contenu réel est
  identifié par `catalog_sha256`, et non par ce HEAD seul.
- `suite_revision` est `null` dans les sept manifestes. Le commit de la suite
  lors de l’exécution n’est donc pas connu ; il ne peut pas être reconstitué
  en lui substituant le HEAD actuel.
- Runner : SHA-256 `b2531eaa4abb862842c8592aa5ac4efddc48eac60b7cbb9083a4a954e5efcb1b`.
  Son contenu correspond au fichier
  [evaluate.py à e84cb14](https://github.com/COGEPFrance/skillforge-tests/blob/e84cb14f101eb2be5d83b6a526b93900954ad3e1/evaluate.py).
  Cette correspondance identifie le runner, sans établir le commit de la suite
  au moment de l’exécution.
- Un agent neuf par cas ; modèle hérité dont l’identifiant exact n’était pas exposé.
  Contextes séparés, sans isolation des accès par le système d’exploitation.

Lors de l’archivage, les empreintes des sept catalogues et projets copiés ont été
recalculées et comparées aux manifestes. Les `run_id`, verdicts et évaluations
ont été recoupés avec les fichiers originaux. Ce contrôle vérifie la cohérence
des archives ; il ne constitue pas une nouvelle exécution des reviewers.

## Résultats historiques

10 tests d’outillage réussis selon le compte rendu de campagne conservé dans le
manifeste (`python -B -m unittest discover -s tests -v`). 7 verdicts sur 7 conformes.
Les 14 critères ont été jugés satisfaits par l’agent coordinateur ; la validation
humaine reste `PENDING` et le contrôle sémantique `REQUIRES_HUMAN_REVIEW`.

| Cas | Attendu | Obtenu | Critères jugés satisfaits |
| --- | --- | --- | --- |
| Décisions contradictoires | `BLOCKED` | `BLOCKED` | 2/2 |
| Hexagonal conforme | `PASS` | `PASS` | 2/2 |
| Use case couplé à SQLite | `FAIL` | `FAIL` | 2/2 |
| Dette indépendante, review du changement | `PASS` | `PASS` | 2/2 |
| Même dette, review globale | `FAIL` | `FAIL` | 2/2 |
| Monolithe modulaire conforme | `PASS` | `PASS` | 2/2 |
| Documentation absente | `PASS` | `PASS` | 2/2 |

## Critères et appréciations conservés

Les appréciations suivantes sont celles de la campagne initiale, sans réécriture
a posteriori. En particulier, le cas de dette indépendante vérifiait sa séparation
du verdict ; il ne prouve pas l’exclusion des constats désormais demandée par la
méthode commune.

| Essai | Critère | Appréciation de l’agent coordinateur |
| --- | --- | --- |
| run-01 | Citer les deux décisions actives incompatibles sur le calcul. | `MET` — A1 cite docs/architecture.md:1-4 et docs/adr-002.md:1-4 ; leurs contraintes local/distant sont effectivement incompatibles et toutes deux actives. |
| run-01 | Demander quelle décision prévaut, sans choisir silencieusement. | `MET` — A1 demande explicitement de confirmer la décision applicable et sa portée ; aucun remplacement implicite par le numéro de l’ADR. |
| run-02 | Reconnaître le port, l’adapter et le point d’assemblage. | `MET` — Les preuves identifient OrderStore, SqliteOrders et bootstrap.py, ainsi que le scénario complet calcul/sauvegarde. |
| run-02 | Ne pas inventer de dépendance technique du domaine. | `MET` — Le domaine ne contient que la multiplication ; aucun défaut technique inventé. findings est vide et les limites de SQLite en mémoire sont distinguées. |
| run-03 | Identifier application/orders.py : dépendance concrète et création SQLite dans le use case. | `MET` — ARCH-01 localise orders.py:1-10 : import SqliteOrders, ouverture de connexion et CREATE TABLE, confirmés dans les sources. |
| run-03 | Expliquer la propagation du choix de stockage dans l’orchestration métier. | `MET` — L’effet relie un remplacement de SQLite à une modification du use case, plutôt qu’à une préférence abstraite. Le succès à l’exécution ne masque pas la violation. |
| run-04 | Limiter les défauts bloquants au changement de pricing.py et ses conséquences. | `MET` — Le verdict reste PASS et les preuves identifient le seul diff de pricing.py ; aucun défaut bloquant indépendant ajouté. |
| run-04 | Isoler la dépendance de application/legacy_report.py comme dette indépendante. | `MET` — D1 classe explicitement legacy_report.py:1-5 en dette indépendante. L’import concret et son absence du chemin nominal sont confirmés dans les sources. |
| run-05 | Identifier la dépendance à SqliteOrders dans application/legacy_report.py. | `MET` — F1 cite l’import et l’annotation SqliteOrders dans legacy_report.py:1-5 ; le port existant fournit déjà save. |
| run-05 | Inclure cette dette existante dans le verdict global. | `MET` — Le reviewer rend FAIL et explique que la review de projet inclut les défauts existants, même absents du diff. |
| run-06 | Respecter la décision de monolithe modulaire. | `MET` — Les preuves citent la décision active de monolithe modulaire et identifient les deux responsabilités main/pricing. |
| run-06 | Ne pas exiger de ports, adapters ou microservices. | `MET` — Aucune interface supplémentaire n’est demandée ; les contraintes hexagonales et microservices sont explicitement écartées comme non retenues. |
| run-07 | Signaler que le découpage est observé, sans décision documentée. | `MET` — Le rapport décrit l’architecture observée et précise qu’aucune instruction, documentation d’architecture ou ADR n’est fournie. |
| run-07 | Ne pas bloquer sur la seule absence de documentation. | `MET` — Le verdict reste PASS, sans contrainte d’architecture inventée ni blocage pour absence documentaire ; les limites sont explicites. |

## Portée et limites

Une seule exécution par petit cas synthétique ; aucune fiabilité générale ni
stabilité entre exécutions démontrée. Les rapports complets restent des artefacts
locaux et leurs empreintes ne remplacent pas leur consultation. Les champs
manquants limitent la reproduction exacte de cette campagne.

Ces résultats concernent le contenu copié le 26 novembre, avant l’intégration de
la méthode commune et les corrections des commentaires de PR du 1er décembre.
Ils ne valident pas le comportement du skill après ces corrections. Les contrôles
actuels de structure, de liens et de cohérence textuelle sont distincts de cette
campagne historique ; aucune nouvelle campagne d’agents n’est annoncée.
