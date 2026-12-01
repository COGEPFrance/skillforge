# Résilience et reprise après panne

## Garanties et pannes concernées

Identifier les traitements, effets et pannes couverts par le contrat : erreur
applicative, dépendance indisponible, réponse perdue, arrêt du processus ou
redémarrage d'infrastructure. Distinguer travail accepté, effet réussi, travail
en attente et échec définitif. Préciser dépendances essentielles et dégradation
optionnelle admise ; ne pas imposer la survie au crash à un traitement best effort.
Les objectifs de temps de reprise ou de perte admissible viennent du projet.

## Délais, annulation et budget de tentatives

- Suivre les timeouts et échéances jusqu'aux opérations effectives, en tenant
  compte du temps déjà passé et des tentatives successives. Un paramètre déclaré
  mais non utilisé ne borne pas un appel. Distinguer délai coopératif et arrêt
  réellement garanti du travail sous-jacent.
- Propager l'annulation selon le contrat ; vérifier libération de ressources,
  travail restant et effets déjà engagés. Ne pas absorber une annulation ou
  la réessayer comme une panne temporaire en produisant un succès apparent.
- Identifier les couches de retry (client, adapter, worker, transport), les
  erreurs éligibles et le nombre total d'appels. Des limites locales peuvent
  se multiplier ; vérifier budget partagé ou composition réellement permise.
- Examiner progression des compteurs, délai entre tentatives, limite globale et
  abandon. Utiliser backoff, jitter ou protection de dépendance si le besoin de
  charge le justifie ; aucun mécanisme universel n'est imposé. Un refus métier
  ou une erreur définitive ne devient pas automatiquement réessayable.

## État durable et chemin de récupération

Pour chaque fenêtre avant/après écriture, publication, acquittement ou checkpoint,
identifier ce qui survit à l'arrêt et la décision prise à la reprise. Un marqueur
« terminé » avant l'effet peut perdre le travail ; un effet avant le marqueur
peut être rejoué. Vérifier identité et idempotence lorsque la garantie l'exige,
avec la [cohérence des données](data-consistency.md).

Suivre le chemin réel de démarrage, découverte, sélection et reprise des travaux.
Une tâche laissée « en cours » doit être récupérable si le contrat le promet.
Un checkpoint, une file ou un état persistant ne prouve pas la présence d'un
mécanisme qui les relit. Examiner propriétaire ancien, récupération après
expiration et effets en cours selon le modèle supporté ; ne pas imposer bail
ou fencing à un traitement avec un seul worker actif garanti.

Distinguer état mémoire, état durable et ressources possédées. Prévoir arrêt
propre et absence de son exécution. Les handlers de shutdown, finally et tâches
de nettoyage ne sont pas garantis lors d'un arrêt brutal du processus.

## Capacité, dégradation et abandon

Examiner limites de concurrence, attente et accumulation selon les garanties :
refus explicite, file bornée, report ou autre politique du projet. Vérifier que
la limite protège le parcours effectivement exécuté, et qu'erreur ou annulation
libère la capacité. Examiner le retour du fournisseur sans tempête de reprises
lorsque charge et parallélisme rendent ce risque pertinent.

Une dépendance optionnelle en panne ne doit pas empêcher un comportement promis
indépendant. Une dépendance essentielle indisponible ne doit pas produire de
faux succès. Après épuisement ou erreur définitive, vérifier état, raison et
informations nécessaires au rejeu ou à l'intervention prévue, sans exiger une
quarantaine particulière. Après réponse ambiguë, vérifier reconnaissance de
l'effet ou réconciliation avant de conclure à son absence et de recommencer.

## Preuves attendues

Relier chaque garantie à sa panne, son point d'interruption, son redémarrage et
son état final. Distinguer logique avec horloge/double, panne SQL réelle,
interruption de processus enfant, coupure réseau et panne d'infrastructure.
Un test de retry ou une exception dans un hook ne prouve pas un crash processus.

Pour une reprise après crash de processus, créer un processus enfant temporaire
dédié au contrôle en cours et l'interrompre réellement au point choisi. Conserver
sa référence de création et son identité, puis vérifier avant toute interruption
qu'il s'agit toujours de cet enfant vivant. Un PID seul, un nom ou une recherche
globale de processus ne suffit pas à établir cette identité ; si elle ne peut
pas être établie, ne pas envoyer de signal. Interdire tout signal à un processus
préexistant, partagé, distant ou de production, même présenté comme un processus
de test.

Définir des timeouts pour la synchronisation, l'attente de fin, le redémarrage
et le nettoyage. Borner le nettoyage aux processus et ressources temporaires
créés par ce contrôle, vérifier leur libération et rapporter tout échec sans
élargir les cibles ni attendre indéfiniment. Après l'arrêt confirmé de l'enfant,
lancer un nouveau processus utilisant uniquement l'état durable partagé, sans
transfert d'état mémoire ; vérifier effets complets, travaux repris, pertes et
doublons. L'arrêt propre peut être testé séparément sans remplacer ce scénario.

N'exiger cette preuve que pour la garantie qui en dépend. Une simulation locale
ne valide pas le fournisseur distant ; une preuve indispensable manquante bloque
sa validation finale. Conserver les limites, commandes et résultats observés,
sans invalider les garanties locales indépendantes ni masquer un défaut établi.
