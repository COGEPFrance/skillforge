---
name: review-lib
description: "Examiner l’utilité et les garanties d’un composant partagé, de sa fonction à son API, sans imposer une abstraction supplémentaire. Produire une revue sans corriger les fichiers."
---

# review-lib

## Périmètre

Examiner l’utilité et les garanties d’un composant partagé, de sa fonction à son API, sans imposer une abstraction supplémentaire.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [architecture](../../../references/architecture.md)
- [code-quality](../../../references/code-quality.md)
- Si le brief retient Arclith : [profil et délégation](../../../references/profiles/python-arclith.md)

## Examen

1. Identifier la capacité attendue et examiner la réutilisation du socle, de la bibliothèque standard et des dépendances déjà retenues.
2. Comparer le contrat à ses consommateurs : entrées, résultats, erreurs, effets secondaires, état partagé et cycle de vie pertinents.
3. Suivre un usage réel et les cas limites ou échecs qui peuvent contredire une promesse ; vérifier que le composant ne perd pas d’information ou ne masque pas un échec en succès.
4. Justifier cohésion et dépendances par le besoin : un consommateur peut suffire, plusieurs consommateurs ne prouvent pas une bonne abstraction. Accepter une fonction simple sans exiger paquet, classe ou interface.
5. Utiliser les contrôles disponibles dans un environnement isolé et autorisé ; relier les défauts au contrat et à leurs conséquences.

## Contrôles ciblés

Justifier abstraction, héritage ou mixin par un contrat et des consommateurs réels. Pour un [dispatch](../../../references/architecture.md#contrats-python-et-dispatch), vérifier typage, initialisation explicite, rejet des types inconnus et couverture des configurations supportées. Ne pas imposer un registre à une famille petite et stable.

## Restitution

Appliquer le [format commun de résultat et de commentaire](../../../workflows/review-result.md).

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
