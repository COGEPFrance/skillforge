# Tests et preuves

- Choisir des tests qui vérifient les comportements et risques du changement, plutôt que reproduire son implémentation.
- Distinguer tests unitaires, intégration entre composants réels, contrats entre services et scénarios de crash ou de charge.
- Isoler les dépendances des tests unitaires ; utiliser une infrastructure de test adaptée pour les garanties qui dépendent d’un système réel.
- Cibler cas nominaux, erreurs et limites pertinentes, avec des assertions capables de détecter le défaut recherché.
- Exécuter les tests existants dès le développement ; ne pas attendre la phase de création de nouveaux tests.
- Conserver commandes, environnement et résultats observés ; un test non exécuté ou une dépendance absente ne vaut pas réussite.
- Écrire ou adapter les tests uniquement pendant la phase de tests enregistrée. Elle peut précéder ou suivre code et documentation ; ne pas modifier ces artefacts en même temps. Distinguer un échec attendu sur le comportement absent d’un test défectueux. Si la production doit changer, suspendre la phase et appliquer la [boucle de correction](../workflows/correction-loop.md).

## Preuves attendues

Relier les scénarios aux comportements et risques. Pour les tests de crash et de charge, lire aussi les référentiels de résilience et de performance.

## Pouvoir de détection et fiabilité

Lire préparation, exécution et assertions : une attente calculée par la même
fonction, une simple vérité de valeur ou le retour préconfiguré du composant
mocké peuvent rester verts après une régression. Donner un contre-exemple
précis plutôt qu'exiger une campagne de mutation. Le composant annoncé doit
rester réel ; les interactions ne remplacent les résultats ou états que si
elles constituent elles-mêmes le contrat.

Vérifier l'indépendance des tests, y compris après échec : état global ou de
classe, fixtures partagées, ordre implicite, données persistées et ressources
non nettoyées. Contrôler hasard et horloge lorsque nécessaires ; ne pas qualifier
un test de flaky sans mécanisme concret. Pour l'asynchrone, prouver l'attente
si elle fait partie du contrat. Une erreur d'environnement n'est pas une
régression produit ; une preuve indispensable absente n'est pas une réussite.

## Non-régression et représentations acceptées

- Chaque correction de bug doit être protégée par un test de non-régression
  capable de détecter le défaut initial ; un test existant suffit s’il couvre
  réellement ce scénario. En revue, lire préparation, entrées et assertions pour
  relier chaque comportement modifié à ses preuves, au-delà du pourcentage de
  couverture. Signaler les comportements ou invariants concrets non vérifiés,
  même si tous les tests existants passent.
- Si la validation accepte plusieurs représentations, couvrir au moins une
  forme acceptée non canonique et son parcours pertinent : normalisation,
  recherche, comparaison, persistance et sérialisation. Vérifier une identité
  cohérente ; sinon, refuser explicitement cette forme dans le contrat.
- Pour les contraintes et configurations modifiées, couvrir les valeurs
  auparavant supportées et les frontières pertinentes selon les
  [critères de compatibilité](compatibility.md#valeurs-acceptées-et-validations).

## Cohérence durable et concurrence

Lire ces critères pour les gardes historiques, réservations, verrous, unicité
ou écritures multiples concernés par le changement. Les scénarios suivent
l’[invariant et les transitions applicables](data-consistency.md).

- Pour un garde historique, vérifier un enregistrement qui doit bloquer et un
  autre qui ne partage qu’une partie de la clé et ne doit pas bloquer.
- Couvrir création, rejeu, remplacement autorisé, changement de propriétaire,
  désactivation, suppression et nettoyage pertinents, ainsi que les échecs entre
  écritures. Vérifier absence d’entité partielle, de réservation orpheline et de
  libération prématurée après refus ou panne.
- Couvrir les chemins de persistance matériellement différents, notamment une
  création avant réservation d’unicité. Des tests sur des entités préexistantes
  ne prouvent pas ce chemin. Inclure les sous-types ou collections distincts
  lorsque l’invariant est global.
- Après la fin de toutes les opérations concurrentes, vérifier l’état durable
  complet des gagnants et perdants : nombre et contenu des entités, claims ou
  verrous, propriétaires et références selon l’invariant. Le seul nombre de
  succès ou code d’erreur ne démontre pas l’absence de mutation résiduelle.
- Utiliser le niveau de test et l’infrastructure isolée qui prouvent la garantie
  réelle. Ne pas simuler une transaction ou une contrainte de base pour prétendre
  en avoir démontré le comportement.

## Tests unitaires Python

Consulter ce détail pour écrire ou modifier des TU Python, pas pour imposer des
mocks aux tests d’intégration ou de contrat.

- Privilégier `unittest.mock` pour les dépendances des nouveaux TU :
  `create_autospec(..., instance=True, spec_set=True)` si une interface exploitable
  existe, `AsyncMock` seulement pour les opérations asynchrones, assertions
  `assert_awaited...` pour les attentes contractuelles. Le composant testé et les
  données Pydantic restent réels. Injecter avant de recourir à `patch`, appliqué
  là où le symbole est utilisé ; configurer seulement le scénario nécessaire.
- Suivre les conventions explicites du projet pour les doubles. Sans règle,
  choisir mock, stub ou fake selon la garantie : double fidèle au contrat,
  état indépendant et erreurs pertinentes, sans recopier la logique testée.
  Un fake n'est pas un défaut par sa seule présence ; un mock ne démontre pas
  le comportement du fournisseur. Les infrastructures réelles et leurs jeux
  de données dédiés relèvent de l'intégration. Ne pas déclencher de migration
  générale ni modifier la production pour adapter un double.
- Lire la définition d’une fixture avant réemploi, l’injecter par paramètre et
  garder un état indépendant par test (scope `function` pour les mocks, sauf
  isolation équivalente démontrée). Réglages communs dans la fixture, scénario
  dans le test. Examiner tous les usages avant de modifier une fixture partagée ;
  garder un mock local si les usages divergent.
- Partager une fixture lorsqu’un vrai réglage commun est réutilisé ; ne pas
  imposer un `conftest.py` racine ni le partage automatique dès deux fichiers.
  Suivre l’organisation du projet, sans supposer des variables ou fixtures MDM.
- Vérifier résultats, erreurs, états ou interactions qui font partie du contrat,
  sans assertions sur une méthode privée ni ordre d’appels sans exigence. Nommer
  le comportement et le contexte ; utiliser le mode asynchrone configuré par le
  projet plutôt qu’imposer un marqueur pytest particulier.
- Pour un invariant sur des champs modifiables, couvrir création et chemins de
  mise à jour valides/invalides pertinents, dont état inchangé après refus. Éviter
  les tests d’instanciation triviaux. Les TU n’appellent ni réseau réel ni
  infrastructure externe et ne dépendent pas d’attentes temporelles réelles.

## Tests métier et intégration en CI

Identifier les preuves des règles métier (use cases, invariants, calculs et
validations des entités), sans base ni réseau pour les tests unitaires :
composants métier et données réels, dépendances isolées. Suivre l'organisation
et les exigences CI du projet ; distinguer suites ou jobs lorsque cela rend les
preuves et échecs exploitables, sans imposer un job dédié à tout petit projet.
Séparer les garanties des adaptateurs et de l'intégration entre composants réels.
Prioriser les règles métier sans reporter les garanties critiques d’un
adaptateur, comme l’isolation des données ou les transactions.

Pour l’intégration, utiliser une base ou une infrastructure dédiée aux tests,
avec jeux de données conçus pour les scénarios, préparation reproductible et
réinitialisation entre tests. Ne pas utiliser de données ou services de
production. Vérifier les contraintes et comportements du système réel.

Les jobs peuvent s’exécuter en parallèle pour vérifier des artefacts déjà
produits, avec les contrôles applicables requis avant fusion. Ce parallélisme CI
n’autorise pas la production simultanée de code, tests et documentation. Distinguer
les mesures métier et techniques lorsque leur agrégation masquerait des règles
métier insuffisamment testées, selon les exigences du projet.

## Contrôles d’architecture et couverture

Lire ce détail si une frontière critique justifie une protection automatique ou
si la couverture fait partie de la validation du projet.

Définir les sources analysées et les éventuels artefacts produits par une
préparation explicite et reproductible. Inclure les nouvelles sources de ce
périmètre, même non ajoutées à Git ; exclure caches, fichiers temporaires,
dépendances externes et résidus étrangers. Ne pas assimiler tout répertoire à un
module du projet. À sources et préparation identiques, les résultats restent
indépendants des résidus locaux.

Un test d’import, d’AST ou l’outil du projet peut protéger une frontière critique
ou la couverture d’un registre ; ne pas en ajouter pour chaque convention de
style. Ne pas bannir tout import `pathlib`/`json` ou toute dataclass par une
recherche textuelle aveugle : vérifier la responsabilité et le périmètre Python
concernés, en conservant Pydantic pour les classes de données structurées.

Appliquer les seuils, sources et exclusions explicitement définis par le projet,
en vérifiant la mesure de la révision concernée. Sans seuil, ne pas inventer de
minimum universel ni faire de l'absence de métrique un défaut en soi. Expliquer
les exclusions porteuses de risques ; ne pas écarter automatiquement entités,
DTO ou assemblage contenant des comportements. Tester les garanties
significatives indépendamment du pourcentage : même 100 % de lignes exécutées
ne prouve pas que les assertions détectent une régression. Suivre l'organisation
du projet sans migration systématique vers un chemin de tests imposé.
