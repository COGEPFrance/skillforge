---
name: review-code
description: "Examiner correction locale, petites fonctions, responsabilités, entrées/sorties et absence de duplication inutile. Produire une revue du code sans corriger les fichiers."
---

# review-code

## Périmètre

Vérifier que l’implémentation est localement correcte, compréhensible, maintenable et testable. Privilégier les petites fonctions à responsabilité unique, les entrées/sorties limitées et la mutualisation d’un concept ou d’une règle dont le contrat et les évolutions sont communs. Le périmètre, changement ou projet, est cadré par la méthode commune.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [code-quality](../../../references/code-quality.md)

## Examen

1. Identifier révision, phase, besoin et conventions applicables via la méthode commune. Pour un projet sans diff, examiner l’état fourni sans inventer de base Git.
2. Suivre les entrées jusqu’au résultat : conditions, branches, bornes, valeurs absentes, collections vides et erreurs. Confronter le comportement observé au contrat plutôt qu’au seul succès des outils.
3. Examiner chaque fonction : responsabilité, taille, niveau d’abstraction, paramètres et résultats. Repérer les blocs séparables, les intentions commandées par des booléens et les données sans rapport regroupées dans une même API. Une fonction correcte à l’exécution peut encore présenter un défaut démontré de maintenabilité ou de testabilité.
4. Rechercher dans le périmètre et ses consommateurs les occurrences d’un même concept ou d’une même règle dont le contrat et les évolutions sont communs. Vérifier la mutualisation dans le périmètre autorisé ; une ressemblance d’implémentation ne suffit pas. Pour les variantes, examiner spécialisation, héritage ou composition selon le contrat. Vérifier que l’extraction simplifie les responsabilités et ne déplace pas la complexité derrière un objet fourre-tout.
5. Suivre mutations, état partagé entre appels, effets répétés et durée de vie des ressources. Pour le code asynchrone concerné, vérifier attente, propagation des erreurs et nettoyage utiles au chemin examiné.
6. Examiner typage, gestion d’erreurs et contrôles configurés ; utiliser les vérifications pertinentes dans un environnement isolé et autorisé. Distinguer défaut du code, non-conformité explicite et outil indisponible ; ne pas annoncer de résultat non obtenu.

## Contrôles ciblés

Appliquer les [critères de découpage et mutualisation](../../../references/code-quality.md#fonctions-responsabilités-et-mutualisation), puis les [contrôles de typage et erreurs](../../../references/code-quality.md#typage-python-et-contrôles). Les métriques aident à localiser les problèmes ; expliciter responsabilités mélangées, charge de compréhension ou modification répétée plutôt que se contenter d’un slogan. Respecter un seuil bloquant configuré par le projet, sans inventer une limite universelle de lignes ou de paramètres.

Pour chaque fichier ajouté, déplacé ou dont le rôle change, établir sa
responsabilité et ses usages. Chercher un fichier existant dont la
responsabilité permet d’accueillir le changement. Vérifier que l’emplacement
retenu respecte les frontières et les conventions du projet. Vérifier la présence
des fichiers nécessaires dans la révision examinée et suivre les références
affectées par un déplacement ou une suppression, y compris hors des imports.

Vérifier si un retour anticipé rend un cas de sortie plus clair et réduit
l’imbrication du chemin nominal. Signaler le point lorsque le gain de
lisibilité est concret.

En revue finale, examiner la maintenabilité sur le diff complet, y compris
le code ajouté pour corriger les constats fonctionnels.

Les reviewers de composants approfondissent leurs contrats et les reviewers spécialisés leurs risques. Signaler tout défaut directement démontré dans le périmètre, même s’il relève aussi d’un autre reviewer, sans certifier ses garanties spécialisées.

## Restitution

Appliquer le [format commun de résultat et de commentaire](../../../workflows/review-result.md).

Pour un défaut de maintenabilité ou de testabilité, expliciter la difficulté démontrée : responsabilités mélangées, charge de compréhension ou modification répétée d’une même règle. La seule absence d’un outil non requis ne constitue pas un blocage.

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
