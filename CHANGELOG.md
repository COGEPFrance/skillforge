# Changelog

## Non publié

### PR [#27 — Revue groupée des PR](https://github.com/COGEPFrance/skillforge/pull/27)

- Termine les contrôles indépendants d’une revue ponctuelle malgré un échec.
- Vérifie les variantes d’une garantie modifiée dans la même passe et publie
  ensemble les constats confirmés et le suivi des fils existants.

### PR [#26 — Suivi des discussions de revue](https://github.com/COGEPFrance/skillforge/pull/26)

- Demande de lire les réponses des fils de PR, y compris les fils résolus,
  et de vérifier les constats contestés sur la révision examinée.
- Maintient les blocages démontrés dans le verdict et rattache les suivis
  au fil existant.

### PR [#25 — Découpage et lisibilité du code](https://github.com/COGEPFrance/skillforge/pull/25)

- Demande à `review-code` d’examiner les retours anticipés qui clarifient un
  cas de sortie et réduisent l’imbrication du chemin nominal.
- Vérifie le rôle, l’emplacement et la présence des fichiers nécessaires,
  puis réexamine la maintenabilité des correctifs fonctionnels en revue finale.

### PR [#24 — Revue et préparation de livraison](https://github.com/COGEPFrance/skillforge/pull/24)

- Rattache le verdict au commit, à la PR, à l’artefact ou au déploiement préparé,
  avec preuves applicables, dépendances et statut réel de publication.
- Vérifie arrêt et reprise après nouvelles écritures ; accepte les préparations
  et PR empilées sans exiger une publication déjà effectuée.
- Fait revérifier contenu, références et contexte juste avant une action autorisée
  dans les quatre skills de préparation ; préserve les opérations concurrentes.

### PR [#23 — Revue de documentation](https://github.com/COGEPFrance/skillforge/pull/23)

- Vérifie le parcours du lecteur, les prérequis, commandes, résultats et renvois
  utiles, avec sources et versions applicables.
- Distingue contrat proposé, exemple non exécuté et procédure vérifiée ; conserve
  les historiques utiles et proportionne les verdicts aux effets démontrés.
- Précise les contrôles autorisés des procédures sensibles dans la référence
  commune aux skills de rédaction et de revue.

### PR [#22 — Revue de performance](https://github.com/COGEPFrance/skillforge/pull/22)

- Cadre charge, engagements et preuves proportionnées, sans benchmark obligatoire
  ni promesse de scalabilité sur une simple lecture de code.
- Suit le travail réellement terminé, les bornes de ressources et les comparaisons
  équivalentes ; distingue défaut démontré et mesure indispensable indisponible.

### PR [#21 — Revue de compatibilité](https://github.com/COGEPFrance/skillforge/pull/21)

- Cadre les combinaisons de versions réellement supportées et leurs preuves,
  y compris consommateurs stricts, valeurs hors défaut et sémantique des contrats.
- Vérifie coexistence, données historiques, migrations et reprise après nouvelles
  écritures ; distingue rupture autorisée, régression et preuve indispensable absente.
- Rend l’usage d’Arclith conditionnel au projet dans la référence commune.

### [Revue de sécurité](https://github.com/COGEPFrance/skillforge/pull/20)

- Suit acteurs, frontières de confiance et droits jusqu'aux données/effets,
  avec refus, chemins secondaires et erreurs du mécanisme de contrôle.
- Distingue validation, protection des usages sensibles, exposition et privilèges.
- Autorise la variation des entrées synthétiques pour les contrôles négatifs,
  sans modifier les sources examinées ni la production.
- Contextualise dépendances et preuves ; conditionne Arclith au projet et
  conserve des verdicts limités au périmètre, sans exploitation destructive requise.

### PR [#19 — Revue et production de l’observabilité](https://github.com/COGEPFrance/skillforge/pull/19)

- Relie questions d'exploitation, câblage réel et justesse des signaux ; précise
  contexte concurrent, exposition, cardinalité et échantillonnage.
- Distingue émission, export et consultation ; respecte les dépendances
  optionnelles et conditionne Arclith au projet dans les deux skills.
- Précise le niveau de preuve dès la description de l’instrumentation ; autorise
  l’inspection en lecture seule d’artefacts existants autorisés avec restitutions
  expurgées, tout en réservant les scénarios exécutés aux données synthétiques.
- Aligne instrument-service sur ces garanties et sur les preuves réellement
  disponibles, sans imposer les trois types de signaux ou une chaîne distante.

### PR [#18 — Revue de résilience](https://github.com/COGEPFrance/skillforge/pull/18)

- Suit délais, annulation et budget global de retries jusqu'aux opérations réelles.
- Examine découverte et récupération après arrêt, checkpoints, capacité et abandon.
- Distingue injection d'erreur, interruption réelle de processus et panne
  d'infrastructure ; adapte les exigences au contrat sans imposer de pattern.
- Réserve l’interruption réelle à un enfant temporaire créé par le test, avec
  identité vérifiée, timeouts et nettoyage borné ; exclut les processus préexistants,
  partagés, distants et de production.
- Aligne le skill de test de reprise : injection d’erreur pour les garanties
  locales, crash réel et nouveau processus sur le seul état durable pour la
  reprise de processus.

### PR [#17 — Revue de cohérence des données](https://github.com/COGEPFrance/skillforge/pull/17)

- Part des invariants, sources de vérité et garanties immédiates ou différées.
- Suit représentations, transactions effectives, concurrence et propriété des
  réservations ; précise résultats ambigus, rejeux, migrations et convergence.
- Conditionne la coexistence des versions à la stratégie supportée, sans
  dispenser de vérifier les données existantes lors d’un arrêt coordonné.
- Décrit les résultats ambigus par l’absence de réponse certaine après envoi,
  indépendamment d’un langage ou d’un type d’exception.
- Adapte les preuves au moteur et à la configuration sans imposer de pattern,
  et coordonne les revues voisines sans reporter les défauts établis.

### PR [#16 — Revue des échanges de messages](https://github.com/COGEPFrance/skillforge/pull/16)

- Suit le parcours réellement câblé, distingue publication, livraison et effet
  métier, et vérifie identité, acquittements et fenêtres de panne applicables.
- Précise ordre par clé, versions, retries et erreurs définitives sans imposer
  un broker ou un pattern. Arclith est conditionné au choix du projet.
- Précise le point de confirmation de publication et sa garantie ; ne déduit
  pas la durabilité du seul retour sans erreur. Conditionne les contrôles de
  rejeu et de coexistence aux capacités et déploiements supportés.
- Sépare preuves applicatives et garanties du transport ; coordonne les revues
  de cohérence et résilience sans reporter les défauts directement démontrés.

### PR [#15 — Revue des tests](https://github.com/COGEPFrance/skillforge/pull/15)

- Relie les scénarios aux garanties et au pouvoir de détection des assertions,
  distingue doubles, intégration réelle et preuves manquantes.
- Précise isolation, ordre, nettoyage et attente asynchrone ; conserve les
  validations préliminaires sans certifier un comportement encore absent.
- Conserve les décisions utilisateur existantes : mocks pour les nouveaux TU,
  couverture minimale de 80 % avec 90 % visés, suite et job métier isolés en CI
  et couverture métier séparée. Maintient la cohérence avec les producteurs,
  le README et le journal des arbitrages, sans nouvel assouplissement de politique.

### PR [#14 — Configuration et intégration de service](https://github.com/COGEPFrance/skillforge/pull/14)

- Suit les valeurs effectives, unités, priorités, contraintes croisées, modes et
  moment d’application de la configuration, avec refus des replis non prévus.
- Vérifie le point d’entrée réel, la sélection et l’usage des composants, les
  parcours fonctionnels et les ressources à l’arrêt et en démarrage échoué.
- Distingue preuves par mocks, garanties de fournisseurs réels, dépendances
  indispensables et capacités optionnelles, sans imposer un framework.
- Borne les contrôles de cycle de vie aux ressources et chemins affectés ou
  rendus pertinents par le changement ; conserve la portée annoncée en revue de projet.
- Raccorde le référentiel d’intégration au catalogue commun et au skill de
  production ; délègue la restitution des deux reviewers au format commun.
- Accompagne ces critères de douze cas dans le dépôt de tests : configuration
  effective, bootstrap livré, ressources et garanties manquantes ou optionnelles.

### PR [#13 — Review du code local](https://github.com/COGEPFrance/skillforge/pull/13)

- Précise correction locale, états partagés, erreurs et asynchronisme ; conserve
  la méthode commune et les frontières avec les reviewers spécialisés.
- Renforce petites fonctions, responsabilité unique, entrées/sorties limitées
  et mutualisation d’un même traitement, y compris avant toute divergence.
- Autorise les spécialisations par héritage ou dérivation lorsque le contrat
  commun tient ; évite l’héritage imposé et les objets fourre-tout.
- Explicite la condition sémantique et le périmètre autorisé de mutualisation ;
  distingue revue de changement et revue de projet dans la méthode commune.
- Délègue les champs des constats au format partagé de résultat et de commentaire.
- Accompagne ces critères de neuf cas dans le dépôt de tests, dont des fonctions
  correctes à l’exécution mais insuffisamment découpées ou inutilement dupliquées.

### PR [#11 — Contrats et composants](https://github.com/COGEPFrance/skillforge/pull/11)

- Précise les responsabilités des reviews lib, modèles métier, ports, use cases
  et adapters ; part du besoin et des sources du contrat avant les mécanismes.
- Examine les garanties des bibliothèques sans imposer plusieurs consommateurs,
  les transitions métier avant Pydantic, la sémantique des ports, l’ordre des
  décisions et effets, et les garanties réellement obtenues par les adapters.
- Distingue périmètre changement/projet, hypothèses et décisions indispensables,
  preuves disponibles et limites des autres revues spécialisées.
- Centralise le cadrage dans la méthode commune et la restitution dans le
  format partagé de résultat et de commentaire. Rend explicite la conformité
  de l’adapter au port et distingue preuves techniques et simulations.
- Ajoute seize cas dans le dépôt de tests compagnon, dont une régression sur les
  garanties définies dans la documentation sans répétition dans les docstrings.

### PR [#10 — Review d’architecture et cas d’essai](https://github.com/COGEPFrance/skillforge/pull/10)

- Fait partir la revue d’architecture des décisions documentées et du besoin du
  projet ; rend les critères hexagonaux et microservices conditionnels.
- Ajoute une lecture globale des responsabilités, dépendances et scénarios,
  avec distinction entre review de changement et review globale du projet.
- Précise le traitement des décisions absentes ou contradictoires, de la dette
  indépendante et des frontières avec les autres reviewers.
- Clarifie périmètre et phase de validation, exclut la dette indépendante des
  constats de PR et nomme les revues spécialisées auxquelles passer le relais.
- Archive les manifestes et critères de la première campagne avec leurs limites
  de traçabilité ; exige un lien durable vers les preuves depuis la PR.
- Définit l’évaluation progressive des skills avec le dépôt local séparé
  `skillforge-tests`, ses cas et ses attentes. L’outillage de préparation ne
  remplace ni une exécution du reviewer ni l’évaluation de ses constats.

### PR [#12 — Méthode et contrôles des revues de PR](https://github.com/COGEPFrance/skillforge/pull/12)

- Cadre les dépôts, sources applicables et diffs complets depuis le merge-base
  dans une méthode commune chargée par les 20 skills de revue.
- Précise la compatibilité des valeurs et validations, l’identité des gardes
  historiques, le cycle de vie des réservations et les entrelacements concurrents.
- Exige les preuves de non-régression, de normalisation et d’état durable complet,
  et la réutilisation des contrats et réponses d’erreur adaptés au flux existant.
- Définit les gravités et commentaires prêts à publier, sans publication
  automatique ; conserve les verdicts, contrôles autorisés et choix de tests.

### PR [#9 — Personnalisation des skills](https://github.com/COGEPFrance/skillforge/pull/9)

- Intègre les règles partagées dans les références de production et de revue,
  notamment contrats typés, modèles Pydantic, invariants et mises à jour validées.
- Impose `Field` avec description et exemples synthétiques sur chaque champ
  Pydantic déclaré, en production et en revue ; conserve les métadonnées des
  champs hérités. Retire les exemples métier et suffixes des critères génériques
  de modèles, ainsi que le récit du revert dans le journal d’arbitrages.
- Rend l’ordre des phases code, tests et documentation libre tout en imposant
  une seule phase active, terminée et validée avant la suivante. Clarifie les
  validations préliminaires, les réserves de preuves et les reprises après correction.
- Limite chaque PR à un sujet cohérent et privilégie de petites livraisons
  autonomes avec dépendances, rollback et avancement traçables dans le changelog.
- Conserve les mocks pour les nouveaux TU et le minimum de couverture de 80 %
  (90 % visés). Prévoit une suite métier isolée en CI, une couverture métier
  distincte et l’intégration sur base/infrastructure et jeux de données dédiés.
- Retire du catalogue `scaffold-arclith-service` et `apply-arclith-blueprint` :
  les consommateurs doivent utiliser les skills propriétaires Arclith. Le
  catalogue passe de 48 à 46 skills ; les workflows communs conservent le routage
  et les validations, sans dupliquer les procédures du framework.
- Retire les conventions locales de chemins et suffixes des règles de modèles
  métier. Rend les références autonomes et les liens des sources historiques
  indépendants du dossier local d’anciennes règles, dont la suppression reste à venir.

Cette section décrit le contenu proposé par la PR ; aucune version ni release
n’est publiée par cette entrée. Le changement porte sur des instructions et
n’introduit ni moteur d’agents, ni installation automatique, ni CI de service
consommateur. Pour revenir au catalogue précédent, rétablir ensemble ses skills
et les workflows/références associés.
