---
name: review-domain-models
description: "Examiner les états et transitions des modèles métier avant leurs mécanismes de validation, et vérifier la préservation des invariants. Produire une revue sans corriger les fichiers."
---

# review-domain-models

## Périmètre

Examiner les états et transitions des modèles métier avant leurs mécanismes de validation, et vérifier la préservation des invariants.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [domain-models](../../../references/domain-models.md)

## Examen

1. Reconstituer identité, états autorisés, invariants et transitions à partir des règles métier applicables ; distinguer entité, valeur, agrégat, DTO et modèle externe.
2. Suivre création, transitions, mutations et reconstructions utilisées par les consommateurs. Vérifier les refus attendus, l’absence d’état partiellement modifié après échec et les chemins contournant la validation.
3. Vérifier où sont protégées les règles : un modèle structurellement valide peut accepter une transition métier interdite. Ne pas inventer une règle métier absente.
4. Examiner ensuite les mécanismes de la technologie retenue, les conversions aux frontières et les métadonnées exigées. Respecter les décisions Python/Pydantic du catalogue.
5. Exercer les cas valides, invalides et transitions pertinents dans un environnement isolé et autorisé ; limiter les garanties aux chemins réellement examinés.

## Compatibilité des validations

Pour une contrainte, un défaut, un validateur ou un modèle modifié, comparer les
[valeurs acceptées avant et après](../../../references/compatibility.md#valeurs-acceptées-et-validations)
et leurs représentations jusqu’à la recherche, la persistance et la sérialisation.

## Points ciblés Python

Appliquer les [critères Pydantic](../../../references/domain-models.md#python--pydantic) : chaque champ déclaré utilise `Field` avec `description` explicite et `examples` représentatifs, synthétiques et sans données sensibles ; vérifier les métadonnées héritées sans exiger une redéclaration. Contrôler aussi les contraintes locales déclaratives, invariants croisés, état inchangé après mise à jour refusée, absence de contournement par copie ou dictionnaire, chaîne d’héritage unique. Vérifier la responsabilité de chaque modèle avant une mutualisation ; un nom ou des champs similaires ne prouvent pas un contrat commun.

## Restitution

Appliquer le [format commun de résultat et de commentaire](../../../workflows/review-result.md).

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
