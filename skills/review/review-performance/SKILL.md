---
name: review-performance
description: "Examiner les objectifs et preuves de performance du changement. Produire une revue spécialisée sans corriger les fichiers."
---

# review-performance

## Périmètre

Vérifier les effets du changement sur les chemins, volumes et budgets applicables au projet. Distinguer comportement fonctionnel conservé, ressources bornées et objectifs mesurés ; ne pas élargir la revue en audit général ou en campagne de charge systématique.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [performance](../../../references/performance.md)

## Examen

1. Identifier la révision, la phase et les engagements du projet : charge, données, latence, débit, délais de traitement et budgets de ressources pertinents. Lire les objectifs dans la documentation applicable ; leur absence n’impose pas à elle seule un blocage.
2. Suivre le chemin complet : accès aux données, calculs, appels, sérialisation et travail différé. Distinguer temps de réponse, travail réellement terminé et accumulation ; vérifier que le résultat et les effets requis sont conservés.
3. Examiner les bornes et la croissance des coûts aux volumes supportés : mémoire, lots, pagination, concurrence, files et pools. Relier une complexité ou un nombre d’appels au chemin atteignable et à la charge ; ne pas déduire une latence de la seule notation algorithmique.
4. Évaluer les preuves disponibles selon les [critères de mesure](../../../references/performance.md). Comparer des charges, environnements et contrats équivalents ; distinguer mesure observée, raisonnement statique et hypothèse. Un comptage peut établir un défaut sans benchmark de charge ; il ne prouve pas un gain temporel chiffré.
5. Exécuter uniquement les contrôles proportionnés dans un environnement isolé autorisé. Borner durée, volume et concurrence ; ne pas lancer de charge sur une dépendance partagée ou la production sans autorisation explicite. Une limite de l’environnement ne prouve pas une saturation du produit.

## Restitution

Appliquer le [format de résultat](../../../workflows/review-result.md) : `PASS`, `FAIL` ou `BLOCKED`, preuves, limites et corrections attendues. Un engagement applicable violé de manière démontrée donne `FAIL` ; une preuve indispensable indisponible donne `BLOCKED`, avec le prérequis de reprise. Un changement simple sans objectif chiffré peut recevoir `PASS` sur les garanties vérifiées, sans promesse de débit, gain ou scalabilité. Ne pas bloquer systématiquement sur un benchmark absent ni valider un objectif qui exige une mesure manquante. Préciser les garanties reportées lors d’une revue préliminaire.

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
