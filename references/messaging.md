# Échanges de messages

## Contrat et parcours réel

- Identifier le bénéfice attendu, l'intention (commande ou événement), les
  producteurs, consommateurs, destinations et effets métier. Partir des briefs,
  contrats et configurations applicables au projet.
- Distinguer acceptation de publication, livraison au consommateur et effet
  métier réussi. Identifier le point exact qui confirme l'acceptation et sa
  garantie : acceptation locale par le client, réception par le transport ou
  persistance durable selon le contrat effectif. Un retour sans erreur ne
  prouve pas à lui seul une publication durable. Énoncer les garanties
  nécessaires et leur périmètre ; ne pas déduire une unicité d'effet d'une
  promesse de livraison seule.
- Suivre sérialisation et enveloppe, routage et abonnements, validation et
  handler réellement sélectionné. Vérifier les champs, représentations et
  versions supportées selon le cycle de vie des messages et la stratégie de
  déploiement du projet. Vérifier la compatibilité des anciens messages rejoués
  ou des versions coexistantes lorsque le rejeu ou le déploiement progressif
  sont prévus ; ne pas imposer ces capacités à un flux qui ne les supporte pas.
  Un test direct du handler peut contourner un mauvais routage.
- Réutiliser les capacités du socle et du transport effectivement retenus ;
  Arclith seulement si choisi par le projet. Leur présence ne prouve ni leur
  bonne configuration ni leur utilisation sur le chemin réel.

## Identité, ordre et effets

- Identifier ce qui rend deux opérations identiques selon le contrat : identité
  stable, portée métier ou tenant, conservation lors des tentatives et rejeux.
  Un contenu identique peut représenter deux opérations légitimes distinctes.
  Un indicateur de livraison répétée ne prouve pas un traitement déjà réussi.
- Si l'idempotence est requise, suivre l'enregistrement du succès, les effets
  associés et les échecs entre eux. Vérifier la concurrence, la rétention et
  l'expiration si ces conditions peuvent violer la garantie. Une marque posée
  avant un effet en échec peut empêcher sa reprise ; une vérification puis une
  écriture séparées peuvent laisser passer deux traitements concurrents.
- Pour les traitements sensibles à l'ordre, identifier clé, portée et règle
  applicable aux messages obsolètes, manquants ou simultanés. Ne pas imposer
  d'ordre global aux opérations indépendantes, ni confondre ordre d'arrivée
  et version métier.
- Positionner les acquittements selon les effets réellement requis et durables.
  Examiner panne après effet avant acquittement, et avant effet après
  acquittement ; expliciter aussi la coupure entre écriture et publication.
  Choisir un mécanisme adapté plutôt qu'imposer une outbox ou inbox.
  Voir [cohérence des données](data-consistency.md) pour l'invariant complet.

## Échecs et reprise

- Distinguer message invalide ou version inconnue, refus métier et panne
  temporaire selon le contrat. Vérifier acquittement, refus, retry ou mise à
  l'écart, sans perte silencieuse ni succès fictif.
- Examiner limites et progression des tentatives, délais, abandon et devenir
  des messages en échec selon les exigences. Un compteur remis à zéro à chaque
  republication peut neutraliser une limite apparente. Ne pas réessayer une
  opération irrémédiablement invalide sans politique explicite.
- Si le rejeu est supporté, préciser autorisation, identité conservée ou nouvelle
  selon l'intention, effets antérieurs et reprise attendue. Transmettre les
  scénarios complémentaires à la [résilience](resilience.md).
- Propager la corrélation sans secrets ; rendre exploitables les informations
  nécessaires pour diagnostiquer retard, accumulation, tentatives et abandon.
  L'audit complet de télémétrie relève de sa revue spécialisée.

## Preuves attendues

Relier chaque garantie à un parcours et à ses preuves : nominal, livraison
répétée, nouvelle opération de contenu identique, message invalide, panne et
interruption lorsque pertinents. Pour ordre et versions, cibler les transitions
supportées plutôt qu'une matrice exhaustive.

Séparer tests de logique applicative, intégration du câblage et validation du
transport réel. Un double n'établit pas les garanties du broker. Une absence de
transport réel ne bloque pas une garantie locale indépendante ; elle bloque la
validation finale d'une garantie indispensable qui dépend de ce transport.
Distinguer garanties requises, observées et réservées sans promettre une
livraison ou une unicité d'effet non démontrée.
