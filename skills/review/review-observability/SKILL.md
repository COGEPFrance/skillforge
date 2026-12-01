---
name: review-observability
description: "Examiner si les signaux réellement produits permettent de diagnostiquer les traitements : émission, justesse, corrélation, exposition et coût. Produire une revue spécialisée sans corriger les fichiers."
---

# review-observability

## Périmètre et questions d'exploitation

Appliquer la [méthode commune](../../../references/review-method.md).
Identifier révision, périmètre projet ou changement et phase préliminaire ou
finale. Partir des questions et garanties du projet : opération échouée, retard,
travail bloqué, débit ou dépendance défaillante. Choisir les signaux nécessaires
selon ces besoins ; logs, métriques et traces ne sont pas tous obligatoires.

Lire les sections pertinentes de [observability](../../../references/observability.md) :
parcours et sémantique pour tout signal, contexte pour asynchronisme/messages,
exposition et coût selon les données et le volume, preuves pour le niveau de
chaîne réellement demandé. Arclith s'applique seulement si le projet le retient.

## Examen

1. Suivre initialisation, configuration effective, niveaux, filtres, handlers,
   instrumentation et exporteurs sur le vrai parcours. Vérifier ce qui est émis
   et consultable ; un logger déclaré ou un exporteur testé seul ne suffit pas.
2. Comparer les signaux au comportement : tentative, opération logique, travail
   accepté et effet réussi. Examiner erreurs, annulations, retries, abandons,
   unités, durées, compteurs et jauges selon leur définition contractuelle.
3. Vérifier corrélation ou liens entre appels, messages et tentatives selon le
   modèle retenu. Examiner concurrence, traitement différé et nettoyage du
   contexte ; un état global peut attribuer un signal à une autre opération.
4. Suivre les données exposées dans messages, champs structurés, exceptions,
   URL, attributs de traces et dimensions de métriques. Vérifier les protections
   sur les sorties effectives, y compris les chemins d'erreur.
5. Examiner cardinalité, volume, échantillonnage et éventuels blocages selon les
   budgets du projet. Une dimension croissant avec chaque requête peut rendre
   le signal inexploitable ; une trace absente par politique explicite n'est
   pas automatiquement un défaut.
6. Vérifier panne de télémétrie et comportement métier selon le contrat. Exécuter
   les contrôles utiles dans l'environnement isolé autorisé, sans modifier les
   entrées ni la production ; conserver commandes, observations et limites.

## Niveaux de preuve et frontières

Distinguer émission locale, export, ingestion et consultation. Une capture de
log ou un collecteur en mémoire peut prouver une émission locale ; il ne valide
pas la réception distante. Une preuve distante indispensable inaccessible
donne `BLOCKED`, sans invalider les garanties locales indépendantes établies.
Une dépendance télémétrique optionnelle indisponible ne doit pas empêcher le
comportement métier promis ; ne pas lui attribuer une réception non observée.

Signaler tout défaut directement établi : fuite, faux succès dans les signaux
ou panne métier causée par l'instrumentation. Transmettre les vérifications
complémentaires aux revues sécurité, résilience, performance et intégration,
sans présumer leurs résultats ni transformer cet examen en audit général.

## Restitution

Appliquer le [format commun](../../../workflows/review-result.md) : `PASS`,
`FAIL` ou `BLOCKED`, questions couvertes, signaux observés, preuves, limites et
corrections attendues. Relier chaque constat à un scénario, un emplacement et
un effet ; distinguer défaut, préférence et hypothèse. En phase préliminaire,
réserver les preuves exigeant l'implémentation ou l'environnement final.

Ne pas corriger les fichiers ni lancer le prochain agent. Le workflow décide
du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
