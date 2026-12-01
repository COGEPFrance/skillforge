---
name: prepare-pull-request
description: "Préparer une PR avec problème, comportement résultant, périmètre et preuves de validation."
---

# prepare-pull-request

## Références

Lire les sections pertinentes de ces références pour le changement ; elles portent les critères communs à la production et à la revue.

- [delivery](../../../references/delivery.md)
- [documentation](../../../references/documentation.md)

## Exécution

1. Vérifier branche source, cible, diff et état distant si accessible. Garder un sujet cohérent et le plus petit incrément livrable possible ; séparer les sujets indépendants et expliciter dépendances et reprise, sans imposer une PR par use case.
2. Décrire la modification finale pour un lecteur sans le contexte du chat, avec validations et limites matérielles. Vérifier l’entrée précise du changelog et sa traçabilité vers la PR, selon le format du projet ; ne pas présenter un changement non livré comme publié.
3. Préparer titre et corps, puis transmettre les artefacts et leurs preuves à `review-delivery`.
4. Publier ou ouvrir la PR seulement après `PASS` de `review-delivery` sur le contenu et si l’action est autorisée. Juste avant, appliquer le [passage à l’action](../../../references/delivery.md#passage-de-la-préparation-à-laction) : vérifier dépôt/worktree, source et cible explicites, contenu attendu et état distant. En cas d’écart, préserver le travail concurrent et réévaluer ; ne pas pousser implicitement la branche courante. Vérifier ensuite base, contenu et lien distants. Ajouter le numéro/lien réel au changelog lorsqu’il existe ; ne pas l’inventer avant ouverture. `FAIL` ou `BLOCKED` impose la [boucle de correction](../../../workflows/correction-loop.md).

## Résultat et passage de relais

Titre, description et branches ; lien si la PR a effectivement été ouverte.

Le passage à `review-delivery` précède la publication et comprend les fichiers concernés, vérifications réellement exécutées, limites et prérequis manquants. Un prérequis indispensable manquant bloque la tâche ; ne pas annoncer une réussite partielle comme validation complète.

Respecter la phase et le périmètre du [parcours de production](../../../workflows/production-sequences.md). Ne pas enchaîner une publication ou une modification externe non autorisée.
