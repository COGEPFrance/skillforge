# Compatibilité

## Engagements et combinaisons requises

- Partir des contrats et décisions applicables du projet : versions supportées, consommateurs, politique de dépréciation/rupture, mode de déploiement et engagements de reprise. Identifier la source et les versions examinées ; ne pas déduire une garantie du seul numéro de version.
- Recenser les API/SDK, événements, données persistées, configurations et dépendances concernés. Examiner aussi les consommateurs stricts, scripts et traitements différés lorsqu’ils font partie du contrat.
- Établir une matrice proportionnée : ancien client → nouveau serveur et nouveau client → ancien serveur, ou ancien/nouveau producteur → ancien/nouveau consommateur, selon les combinaisons réellement requises. Une coexistence n’est pas obligatoire si une transition coordonnée documentée l’exclut effectivement.
- Inclure les anciennes données/messages encore lisibles ou rejouables après retrait des anciens exécutables. La fin de support d’une version de code n’efface pas à elle seule un engagement sur ses données.
- Vérifier les versions réellement livrées des dépendances et leurs contrats utilisés. Appliquer le socle et le blueprint retenus par le projet ; Arclith seulement si le projet l’utilise.

## Forme et comportement des contrats

- Comparer ce qui est accepté et émis, puis la réaction des consommateurs supportés : champs obligatoires/inconnus, suppression, renommage, énumérations et sérialisation. Un champ ajouté peut casser un décodeur strict ; conserver les types peut masquer un changement d’unité ou de sens.
- Selon le contrat concerné, vérifier valeurs par défaut, unités, erreurs et leur représentation, ordre/pagination, identité normalisée et effets observables. Suivre les adaptateurs jusqu’à l’usage réel plutôt que conclure sur leur seule présence.
- Une rupture explicite n’est acceptable que si la politique du projet l’autorise et si versionnement, consommateurs et transition prévus la rendent applicable. Une note de release ou un numéro majeur ne dispense pas de ces preuves.

## Valeurs acceptées et validations

Appliquer ces contrôles lorsqu’un champ d’entrée ou de configuration, une
contrainte, un défaut, un validateur ou un modèle de validation change.

- Comparer les valeurs acceptées avant et après, avec un exemple de frontière
  pertinent, la conséquence d’un refus et le test qui couvre le comportement.
  Passer d’un conteneur non validé à un modèle validé peut modifier le contrat
  même si les types de champs semblent identiques.
- Selon le champ, examiner bornes inclusives/exclusives (`gt`/`ge`, `lt`/`le`),
  zéro, négatifs, absence, `None`, chaîne vide, casse, espaces et alias. Vérifier
  dans le contrat des dépendances les valeurs sentinelles, comme zéro signifiant
  désactivé ou sans limite ; ne pas déduire leur sens du seul nom du champ.
- Suivre les représentations acceptées à travers normalisation, recherche,
  comparaison, persistance et sérialisation. Une forme alternative doit conserver
  la même identité et les mêmes effets, ou être explicitement refusée.
- Pour la configuration, suivre une valeur auparavant valide dans le chargeur
  ou la factory réels, la construction du modèle, l’injection et le démarrage ou
  traitement. Distinguer erreur gérée et service qui ne peut plus démarrer.
- Une valeur supportée hors défaut fait partie du contrat. Signaler une régression
  démontrée avec sa configuration déclenchante et son effet, même sans preuve de
  son utilisation actuelle en production.

## Migration, coexistence et reprise

- Suivre les étapes exécutables de déploiement/migration : préconditions, ancienne version encore active, nouvelle version, données historiques, nouvelles écritures et bascule finale. Vérifier les états intermédiaires nécessaires et l’ordre des opérations ; ne pas imposer un modèle expand/contract si un autre satisfait les engagements.
- Examiner la compatibilité des lecteurs et rédacteurs pendant la coexistence. Une migration qui permet la lecture des données initiales peut empêcher les anciennes écritures ou laisser de nouvelles lignes illisibles.
- Pour le retour arrière, examiner les données effectivement produites par la nouvelle version et les changements de schéma/configuration : revenir au binaire précédent n’implique pas que celui-ci redémarre ou relise ces données.
- Une migration irréversible peut être acceptable si cette limite est autorisée et si un moyen de reprise respecte les objectifs du projet, notamment les écritures qu’une restauration perdrait. Ne pas exiger systématiquement une migration inverse ; ne pas qualifier une sauvegarde de reprise suffisante sans examiner son état et ses pertes.

## Preuves attendues

Énoncer les versions/combinaisons requises, leur contrat, les étapes et les preuves correspondantes : code historique exact, tests de contrats, sérialisation croisée, migration sur données représentatives, écritures pendant coexistence, puis lecture/reprise. Adapter ces contrôles au périmètre et à la phase ; ne pas demander tous les artefacts indistinctement.

Un défaut peut être établi par un chemin statique précis ; une preuve externe réelle n’est indispensable que pour une garantie qui en dépend. Un mock d’un ancien SDK ne certifie pas son comportement réel. Une réussite entre seules versions récentes ne prouve pas une transition compatible.

Distinguer violation démontrée (`FAIL`), preuve/décision indispensable manquante (`BLOCKED`) et garanties vérifiées du périmètre (`PASS`). Lister les combinaisons non vérifiées et les réserves de phase sans affirmer une compatibilité universelle. Regrouper avec les revues configuration, messaging et données les constats de même cause ; la présente revue porte sur le contrat entre versions et son passage effectif.
