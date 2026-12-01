---
name: review-compatibility
description: "Examiner les contrats supportés et les transitions entre versions : consommateurs, coexistence, migrations et reprise. Produire une revue spécialisée sans corriger les fichiers."
---

# review-compatibility

## Périmètre

Vérifier que le changement et son passage entre versions respectent les engagements du projet. Couvrir les consommateurs, formats et chemins supportés concernés ; ne pas transformer la revue en audit général des anciennes versions.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [compatibility](../../../references/compatibility.md)

## Examen

1. Identifier la révision, la phase et les engagements applicables : contrats, versions supportées, politique de rupture/dépréciation, déploiement et reprise. Une intention de changement ne remplace pas un engagement de transition.
2. Établir les combinaisons requises entre clients/serveurs, producteurs/consommateurs et lecteurs/rédacteurs, dans chaque sens pertinent. Inclure les données et messages déjà conservés. Justifier les combinaisons exclues depuis les règles du projet.
3. Suivre les contrats jusqu’à leurs usages effectifs : formes acceptées/émises, erreurs et effets. Une signature ou un schéma identique ne garantit pas la même sémantique ; un ajout n’est pas automatiquement compatible.
4. Examiner l’ordre réel de migration et de déploiement, la coexistence et les états partiels. Vérifier la reprise ou le retour arrière après les écritures de la nouvelle version, pas seulement sur les données initiales. Appliquer les [critères de transition](../../../references/compatibility.md).
5. Relier les preuves à chaque combinaison nécessaire. Utiliser les contrôles locaux pertinents dans un environnement isolé autorisé ; préserver la production. Distinguer comportement observé, preuve statique et garantie d’un fournisseur non vérifiée.

## Valeurs acceptées

Pour un champ, défaut, contrainte ou modèle modifié, appliquer les
[contrôles avant/après](../../../references/compatibility.md#valeurs-acceptées-et-validations).
Inclure les valeurs supportées hors défaut et suivre les formes acceptées
jusqu’à leur usage effectif, y compris le démarrage pour une configuration.

## Restitution

Appliquer le [format de résultat](../../../workflows/review-result.md) : `PASS`, `FAIL` ou `BLOCKED`, preuves, limites et corrections attendues. Une rupture démontrée d’un contrat requis donne `FAIL`. Une rupture volontaire peut être acceptable si sa politique et sa transition sont respectées ; une note de migration seule ne prouve pas leur exécution. Une preuve indispensable manquante donne `BLOCKED`, sans transformer une combinaison explicitement hors support en exigence. Ne pas certifier une transition sur les seuls tests de la dernière version. Préciser les garanties reportées lors d’une revue préliminaire.

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
