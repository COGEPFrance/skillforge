---
name: review-usecases
description: "Examiner si l’orchestration réalise l’intention métier, avec des décisions, refus et effets ordonnés conformément aux contrats. Produire une revue sans corriger les fichiers."
---

# review-usecases

## Périmètre

Examiner si l’orchestration réalise l’intention métier, avec des décisions, refus et effets ordonnés conformément aux contrats.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [architecture](../../../references/architecture.md)
- [domain-models](../../../references/domain-models.md)
- [data-consistency](../../../references/data-consistency.md)

## Examen

1. Reconstituer intention, préconditions, autorisations, résultats et refus attendus à partir du besoin et des contrats utilisés.
2. Suivre le scénario nominal puis les chemins de refus et d’échec : ordre des décisions et appels, invariants, état observable et résultat annoncé.
3. Vérifier qu’un refus intervient avant les effets qu’il doit empêcher ; qu’un échec nécessaire ne devient pas un succès ; et que les promesses des ports suffisent aux effets attendus.
4. Rechercher accès directs à l’infrastructure et décisions ou conversions techniques déplacées dans l’orchestration, selon l’architecture retenue. Ne pas imposer un nouveau service pour une boucle simple ou plusieurs ports.
5. Exercer les chemins utiles dans un environnement isolé et autorisé ; identifier les fenêtres d’effets partiels. Confier leur garantie transactionnelle détaillée à la revue de cohérence des données sans l’annoncer acquise ici.

## Points ciblés

Vérifier les contrats Pydantic pour Python, les autorisations au périmètre métier et leurs refus. Rechercher parsing de protocole, accès fichier/réseau et conversions de persistance dans l’orchestration. Une boucle simple ou plusieurs ports ne suffisent pas à imposer un nouveau service ; démontrer une responsabilité technique distincte.

Rechercher les [contrats et erreurs déjà produits dans le flux](../../../references/architecture.md#contrats-et-erreurs-existants)
avant de valider un nouveau mapping, DTO de transformation ou traitement d’erreur.

## Restitution

Appliquer le [format commun de résultat et de commentaire](../../../workflows/review-result.md).

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
