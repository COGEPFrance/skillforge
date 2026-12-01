---
name: review-adapters
description: "Examiner la conformité d’un adapter à son port en confrontant son comportement technique réel aux garanties du contrat : conversions, absences, erreurs et moment du succès. Produire une revue sans corriger les fichiers."
---

# review-adapters

## Périmètre

Examiner la conformité d’un adapter à son port en confrontant son comportement technique réel aux garanties du contrat : conversions, absences, erreurs et moment du succès.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [architecture](../../../references/architecture.md)
- [compatibility](../../../references/compatibility.md)

## Examen

1. Identifier le contrat servi, ses consommateurs et les garanties pertinentes de la dépendance technique, en recherchant les preuves du projet et de la version utilisée.
2. Comparer résultats, conversions, valeurs absentes et erreurs réelles aux promesses du port. Vérifier les pertes d’information et les distinctions métier effacées.
3. Suivre le moment où le succès est annoncé : une mise en mémoire, un envoi ou un acquittement ne prouve pas à lui seul la garantie attendue. Examiner cycle de vie et libération des ressources lorsque pertinents.
4. Vérifier que l’adapter traduit la technique sans décider à la place du métier. Identifier les garanties de concurrence, atomicité ou reprise nécessaires au contrat, sans imposer un mécanisme systématique.
5. Évaluer les preuves des garanties techniques promises par l’adapter : documentation applicable à la version du fournisseur, code et résultats des contrôles pertinents. Une simulation du fournisseur ne démontre pas son atomicité, sa durabilité ou ses acquittements réels. Si un contrôle sur dépendance réelle est nécessaire, utiliser un environnement isolé et autorisé ; préciser les garanties reportées ou indispensables non vérifiables selon le [format commun](../../../workflows/review-result.md).

## Contrats et erreurs réutilisés

Appliquer les critères de [contrats et erreurs existants](../../../references/architecture.md#contrats-et-erreurs-existants)
aux conversions et erreurs : préserver une réponse normalisée adaptée plutôt
que la reconstruire depuis une exception brute ou ajouter un contrat équivalent.

## Restitution

Appliquer le [format commun de résultat et de commentaire](../../../workflows/review-result.md).

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
