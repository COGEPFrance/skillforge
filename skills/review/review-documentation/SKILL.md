---
name: review-documentation
description: "Examiner l’exactitude et l’utilité d’un document pour son public. Produire une revue spécialisée sans corriger les fichiers."
---

# review-documentation

## Périmètre

Vérifier que le public visé peut accomplir la tâche promise avec le document et les ressources indiquées. Examiner les affirmations et conséquences documentaires du changement, sans audit général ni réécriture selon des préférences rédactionnelles.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [documentation](../../../references/documentation.md)

## Examen

1. Identifier révision, phase, public, tâche et résultat attendu. Respecter les prérequis et connaissances supposés du projet ; ne pas imposer toutes les rubriques d’un manuel à chaque document.
2. Comparer les affirmations aux sources propriétaires et au statut de la version. Si la documentation précède le code, examiner le contrat proposé et ses réserves sans exiger d’implémentation ; à la clôture, confronter le document au comportement vérifié. Distinguer proposition, illustration non exécutée et procédure annoncée comme vérifiée.
3. Parcourir la tâche du lecteur : point de départ, versions, prérequis, commandes/entrées, étapes nécessaires, résultat observable et conduite en cas d’échec lorsqu’elle est requise. Une commande valide isolément ne prouve pas le parcours complet. Appliquer les [critères de parcours](../../../references/documentation.md).
4. Rechercher les pages, exemples et renvois affectés : configuration, limites, formats, architecture, migration et exploitation selon le changement. Vérifier leurs destinations et versions ; préserver les notes historiques identifiées. Une divergence entraîne un constat, pas une correction des fichiers pendant la revue.
5. Utiliser uniquement des contrôles pertinents dans un environnement isolé autorisé. Lire les effets des commandes avant de les lancer ; un exemple ne vaut pas autorisation d’action destructive, de connexion ou de mutation externe. Distinguer preuve statique et procédure effectivement exécutée ; borner les vérifications et signaler leurs limites.

## Configuration et architecture

Comparer exemples et variables documentées aux déclarations et consommateurs réels, avec les mêmes valeurs par défaut. Après un changement d’architecture, rechercher les noms retirés et confronter les descriptions à la version finale, sans supprimer l’historique légitime.

## Restitution

Appliquer le [format de résultat](../../../workflows/review-result.md) : `PASS`, `FAIL` ou `BLOCKED`, preuves, limites et corrections attendues. Une affirmation fausse ou une omission empêchant une tâche requise donne `FAIL` avec son effet concret. Une source/preuve indispensable inaccessible donne `BLOCKED`, sans inventer une contradiction. Un exemple non exécuté explicitement illustratif ou une référence facultative indisponible ne bloque pas automatiquement les garanties vérifiées. Garder les préférences de présentation en suggestions ; ne pas certifier une procédure réelle à partir de la seule plausibilité du texte. Préciser les garanties reportées lors d’une revue préliminaire.

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
