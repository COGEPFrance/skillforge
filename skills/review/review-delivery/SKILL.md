---
name: review-delivery
description: "Examiner le contenu et les prérequis d’un commit, d’une PR, d’une release ou d’un déploiement. Produire une revue spécialisée sans corriger les fichiers."
---

# review-delivery

## Périmètre

Examiner le contenu et les prérequis d’un commit, d’une PR, d’une release ou d’un déploiement. Identifier les fichiers, contrats et preuves utiles ; ne pas élargir cette revue en audit général.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [delivery](../../../references/delivery.md)
- [compatibility](../../../references/compatibility.md)

## Examen

1. Identifier la phase et l’opération examinée : préparation/création de commit, ouverture de PR, release ou déploiement. Préciser ce que le verdict établit ; une PR prête à relire ne signifie pas un déploiement autorisé ou déjà réalisé.
2. Identifier le contenu exact selon les [critères de livraison](../../../references/delivery.md) : index proposé, diff complet et base de PR, artefact construit ou couple artefact/configuration cible. Distinguer cet état du checkout et des résultats d’une autre révision.
3. Rattacher les contrôles et revues requis à ce contenu et à leurs conditions ; distinguer réussi, échoué, en attente, ignoré ou inexécutable. Examiner les changements qui invalident des preuves, sans imposer de tout rejouer pour une modification sans effet sur elles.
4. Examiner dépendances, version, statut des notes, migrations, ordre, critères de réussite/arrêt et reprise selon l’opération. Accepter une PR empilée correctement déclarée pour sa préparation ; vérifier les dépendances effectives avant le déploiement. Ne pas exiger une publication déjà réalisée pour en valider la préparation.
5. Vérifier les préconditions de passage à l’action : identité attendue de branche/contenu, cible et état distant nécessaire. Un changement concurrent exige une réévaluation, sans inclure ou corriger le travail d’autrui. La revue reste en lecture seule et ne publie rien ; contrôles locaux bornés et autorisés uniquement.

## Contenu préparé

Vérifier les fichiers exacts à livrer et les contrôles applicables à cette révision, dont le formatage si pertinent. Contrôler un sujet cohérent par PR, le plus petit incrément livrable pertinent, ses dépendances et son rollback ou moyen de reprise. Vérifier le changelog : effets concrets, corrections, migrations/incompatibilités, PR et version ou statut non publié, sans avancement fictif. Une suggestion de modifier la CI, de publier une issue ou de migrer des tests ne vaut pas autorisation ; distinguer préparation et action effective.

## Restitution

Appliquer le [format de résultat](../../../workflows/review-result.md) : `PASS`, `FAIL` ou `BLOCKED`, preuves, limites et corrections attendues. Donner `FAIL` pour un défaut démontré empêchant l’opération visée et `BLOCKED` pour une preuve ou décision indispensable indisponible. Appliquer la [distinction contexte/plan fautif](../../../references/delivery.md#passage-de-la-préparation-à-laction) : contexte concurrent sans poursuite proposée → `BLOCKED` ; plan proposant de publier le mauvais contenu → `FAIL`. Un contrôle d’une autre révision ne valide pas celle examinée ; il ne prouve pas non plus un défaut du produit. Le `PASS` précise opération, contenu identifié, preuves et préconditions encore à revérifier avant action. Il n’autorise pas à publier et ne certifie pas les résultats futurs d’un déploiement. Préciser les garanties reportées lors d’une revue préliminaire.

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
