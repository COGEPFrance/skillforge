---
name: test-crash-recovery
description: "Vérifier la reprise après interruption brutale d’un traitement dans un environnement isolé."
---

# test-crash-recovery

## Références

Lire les sections pertinentes de ces références pour le changement ; elles portent les critères communs à la production et à la revue.

- [testing](../../../references/testing.md)
- [resilience](../../../references/resilience.md)
- [data-consistency](../../../references/data-consistency.md)

## Exécution

1. Identifier les garanties attendues, les pannes concernées et les fenêtres avant et après effets durables, publications et acquittements.
2. Pour une garantie locale de gestion d’erreur, injecter les erreurs pertinentes dans un environnement de test autorisé. Une exception injectée dans le même interpréteur ne prouve pas une reprise après arrêt de processus.
3. Pour une garantie de reprise après crash de processus, créer un enfant temporaire dédié au test, conserver et vérifier son identité avant de l’interrompre réellement au point choisi. Appliquer les [conditions d’interruption et de nettoyage](../../../references/resilience.md#preuves-attendues) : aucun signal à un processus préexistant, partagé, distant ou de production ; timeouts de synchronisation, attente, reprise et nettoyage borné de ses propres ressources. Ne pas interrompre un processus dont l’identité ne peut pas être établie.
4. Après l’arrêt confirmé de cet enfant, lancer un nouveau processus qui reprend les traitements à partir du seul état durable, sans réutiliser l’état mémoire de l’interpréteur précédent.
5. Vérifier état durable, effets complets, travaux retrouvés, pertes, doublons, idempotence et signaux de reprise. Distinguer les preuves locales, le crash de processus et la panne d’infrastructure ; un arrêt propre ne remplace pas le crash.

## Résultat et passage de relais

Preuves reproductibles des scénarios de crash et des garanties ou défauts observés.

Transmettre les fichiers concernés, vérifications réellement exécutées, limites et prérequis manquants à `review-resilience`. Un prérequis indispensable manquant bloque la tâche ; ne pas annoncer une réussite partielle comme validation complète.

Respecter la phase et le périmètre du [parcours de production](../../../workflows/production-sequences.md). Ne pas enchaîner une publication ou une modification externe non autorisée.
