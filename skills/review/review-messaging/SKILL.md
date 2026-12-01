---
name: review-messaging
description: "Examiner le parcours réel et les garanties applicatives d’un échange de messages : contrat, routage, identité, acquittements et échecs. Produire une revue spécialisée sans corriger les fichiers."
---

# review-messaging

## Périmètre et sources

Appliquer la [méthode commune](../../../references/review-method.md).
Identifier révision, périmètre projet ou changement, phase préliminaire ou
finale, producteurs, consommateurs et contrats du projet. Distinguer intention
(commande ou événement), acceptation, livraison et effet métier attendu.
Ne pas assimiler toute fonction asynchrone à un échange de messages.

Lire [messaging](../../../references/messaging.md) pour les contrôles du flux,
et les [critères de compatibilité](../../../references/compatibility.md) pour
les versions, consommateurs ou représentations modifiés. Les garanties sont
celles du projet et de son transport effectif, sans présumer un broker ou Arclith.

## Examen

1. Suivre le parcours réellement câblé : production et sérialisation, destination,
   routage et abonnement, validation, handler, effets et acquittement. Examiner
   la configuration pertinente ; un handler appelé directement ne prouve pas
   le routage ni le comportement du transport.
2. Comparer la garantie requise aux effets obtenus : moment de l'acquittement,
   point de confirmation de publication et garantie associée, erreurs propagées
   et fenêtres de panne entre persistance, publication, effet métier et
   acquittement.
3. Vérifier identité, doublons, rejeu et concurrence applicables : distinguer une
   livraison répétée d'une nouvelle opération de même contenu, et une opération
   déjà réussie d'une tentative interrompue. Vérifier la portée et la durée de
   la déduplication lorsque la garantie en dépend.
4. Examiner message invalide, refus métier et panne temporaire : politique de
   retry, progression des tentatives, abandon ou reprise et destination finale
   selon le contrat. Vérifier l'ordre seulement là où il est nécessaire, avec
   sa clé et sa portée. Examiner la compatibilité en coexistence ou en rejeu
   lorsque ces capacités sont prévues par le cycle de vie des messages et la
   stratégie de déploiement du projet, sans les imposer aux autres flux.
5. Utiliser les contrôles pertinents dans l'environnement de test autorisé,
   sans modifier les entrées ni la production. Relier les constats à un scénario,
   un emplacement et un effet ; distinguer lecture, simulation et transport réel.

## Frontières et preuves

Signaler tout défaut directement démontré, même à la frontière d'une autre
revue. Transmettre les vérifications complémentaires de transactions et de
reprise à `review-data-consistency` et `review-resilience`, sans reporter un
constat établi ni présumer leur validation. Réserver l'analyse exhaustive de
sécurité, d'observabilité et de performance à leurs revues spécialisées.

Ne pas imposer de broker, outbox, inbox, ordre global ou quarantaine sans
besoin justifié. Une infrastructure ou un mécanisme nommé ne prouve pas sa
configuration ni ses garanties. Les tests applicatifs peuvent suffire à une
garantie locale ; ils ne certifient pas une propriété du transport simulé.

## Restitution

Appliquer le [format commun](../../../workflows/review-result.md) : `PASS`,
`FAIL` ou `BLOCKED`, preuves, limites et corrections attendues. Un défaut de
parcours ou de garantie démontré donne `FAIL`. Une décision ou preuve
indispensable inaccessible donne `BLOCKED`, pas la seule absence de broker,
d'outbox ou de documentation. Réserver explicitement les preuves finales
impossibles lors d'une revue préliminaire. Une dépendance optionnelle absente
ne bloque pas la validation des garanties indépendantes qui sont démontrées.

Ne pas corriger les fichiers ni lancer le prochain agent. Le workflow décide
du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
