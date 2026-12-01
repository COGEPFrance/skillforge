---
name: instrument-service
description: "Instrumenter un service selon ses questions d'exploitation, avec des signaux justes et corrélés, observables au niveau de preuve demandé dans le périmètre autorisé."
---

# instrument-service

## Références et cadrage

Commencer par la [sélection des exigences communes](../../../references/quality-criteria.md),
même en invocation isolée. Identifier phase, périmètre, questions d'exploitation,
signaux nécessaires et garanties locales ou distantes demandées.

- [observability](../../../references/observability.md)
- [performance](../../../references/performance.md)
- [security](../../../references/security.md)
- Si le brief retient Arclith : [profil et délégation](../../../references/profiles/python-arclith.md)

## Exécution

1. Réutiliser les mécanismes du projet et vérifier leur configuration effective.
   Si Arclith est retenu, utiliser l'instrumentation disponible pour sa version
   selon le profil propriétaire ; sinon suivre le socle choisi, sans l'imposer.
2. Instrumenter les transitions et mesures utiles : succès réel, échec,
   annulation, retry ou abandon selon le contrat. Définir unités et portée des
   compteurs/jauges ; distinguer tentative et opération logique. Préserver le
   comportement métier et sa politique face aux pannes de télémétrie.
3. Propager ou lier le contexte entre appels/messages selon le modèle retenu,
   avec isolation des traitements concurrents et nettoyage du contexte possédé.
   Protéger les données sensibles dans chaque sortie et maîtriser dimensions,
   volume et échantillonnage selon les besoins du projet.
4. Vérifier émission et sémantique sur le parcours réel nominal et un échec,
   puis les scénarios pertinents de contexte, capacité ou export. Exécuter les
   tests existants et contrôles ciblés autorisés ; écrire de nouveaux tests ou
   documents relève de leur phase dédiée.

## Résultat et passage de relais

Transmettre à `review-observability` les fichiers modifiés, questions couvertes,
configuration et commandes exécutées, signaux observés, moyens de consultation
et garanties encore réservées. Séparer émission, export, ingestion et consultation.
Un prérequis indispensable manquant bloque sa garantie ; ne pas inventer une API
ou une réception distante. Une dépendance optionnelle absente ne bloque pas une
instrumentation locale indépendante démontrée.

Respecter la phase et le périmètre du [parcours de production](../../../workflows/production-sequences.md).
Ne pas lancer le prochain agent ni une publication externe hors périmètre.
