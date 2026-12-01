---
name: review-resilience
description: "Examiner les garanties face aux pannes et la reprise effective : délais, annulation, retries, état durable, récupération et abandon. Produire une revue spécialisée sans corriger les fichiers."
---

# review-resilience

## Périmètre et contrat

Appliquer la [méthode commune](../../../references/review-method.md).
Identifier révision, périmètre projet ou changement et phase préliminaire ou
finale. Partir des pannes et garanties du projet : dépendance indisponible,
résultat ambigu, arrêt de processus, redémarrage ou infrastructure perdue.
Identifier opérations essentielles, dégradations admises et engagements de
reprise existants, sans inventer de SLA ou de durabilité supplémentaire.

Lire [resilience](../../../references/resilience.md) pour les contrôles du
traitement et les sections de [data-consistency](../../../references/data-consistency.md)
pertinentes pour ses effets durables, réservations et entrelacements.

## Examen

1. Suivre les délais jusqu'aux appels réels : timeout effectif, budget global,
   progression du temps entre étapes et tentatives. Vérifier annulation et
   nettoyage ; un délai expiré ne prouve pas l'arrêt de l'effet distant.
2. Examiner les couches qui réessaient, erreurs éligibles, nombre total d'appels,
   progression des compteurs, délais et abandon. Préserver refus définitif et
   annulation ; vérifier amplification ou saturation selon le besoin, sans
   imposer retry, backoff ou circuit breaker à toute opération.
3. Suivre état durable et points de reprise avant/après chaque effet. Un
   checkpoint doit correspondre au progrès réellement acquis. Après redémarrage,
   identifier le chemin qui retrouve et reprend les travaux interrompus, y
   compris ceux laissés « en cours » ; ne pas présumer un scanner ou scheduler.
4. Examiner propriétaires, ressources occupées, limites de concurrence et travaux
   accumulés pendant la panne. Vérifier arrêt propre, absence d'arrêt propre et
   retour de la dépendance selon le contrat. Ne pas imposer bail ou mécanisme
   distribué si le modèle d'exécution ne le nécessite pas.
5. Pour résultat ambigu ou abandon, suivre reconnaissance de l'opération, rejeu,
   réconciliation ou intervention prévue. Vérifier absence de perte silencieuse,
   de double effet ou de succès fictif et conservation des informations utiles.
6. Exécuter les contrôles pertinents dans un environnement isolé autorisé, sans
   modifier les entrées ni la production. Identifier précisément la panne et
   les effets avant/après récupération ; distinguer faits, hypothèses et limites.

## Nature des preuves et frontières

Distinguer exception injectée, connexion coupée, processus tué, redémarrage
applicatif et redémarrage d'infrastructure. Pour valider une reprise après crash
de processus, vérifier l'interruption réelle d'un enfant temporaire créé par
le test, puis la reprise dans un nouveau processus utilisant uniquement l'état
durable. Ne pas transformer une garantie locale ou un arrêt propre en preuve
de résistance à une panne plus large.

Pour toute sonde de crash, appliquer les [conditions d’interruption et de nettoyage](../../../references/resilience.md#preuves-attendues) :
enfant créé par le contrôle en cours, identité conservée et vérifiée avant tout
signal, timeouts et nettoyage bornés. Aucun signal à un processus préexistant,
partagé, distant ou de production. Une sonde locale ne certifie pas une
coupure électrique ou le comportement d'un fournisseur distant absent.

Signaler immédiatement les défauts établis aux frontières de messaging et
cohérence ; transmettre les vérifications complémentaires sans présumer leurs
résultats. Examiner les informations nécessaires à la reprise sans transformer
la revue en audit complet d'observabilité, de performance ou de sécurité.

## Restitution

Appliquer le [format commun](../../../workflows/review-result.md) : `PASS`,
`FAIL` ou `BLOCKED`, garanties, scénarios, preuves, limites et corrections
attendues. Une garantie rompue démontrée donne `FAIL`. Une preuve ou décision
indispensable inaccessible donne `BLOCKED`, pas la seule absence d'un pattern.
Une dépendance optionnelle absente ne bloque pas les garanties indépendantes
établies. En phase préliminaire, réserver les preuves exigeant l'implémentation
ou l'environnement final.

Ne pas corriger les fichiers ni lancer le prochain agent. Le workflow décide
du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
