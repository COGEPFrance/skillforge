---
name: review-ports
description: "Examiner la sémantique des contrats attendus par les consommateurs, au-delà des signatures et du choix d’interface. Produire une revue sans corriger les fichiers."
---

# review-ports

## Périmètre

Examiner la sémantique des contrats attendus par les consommateurs, au-delà des signatures et du choix d’interface.

## Critères partagés

Appliquer d’abord la [méthode commune de revue](../../../references/review-method.md)
pour cadrer le dépôt, les sources et la comparaison, même en invocation seule.

- [architecture](../../../references/architecture.md)
- [domain-models](../../../references/domain-models.md)

## Examen

1. Partir du besoin du consommateur et identifier les opérations effectivement nécessaires, sans imposer de port supplémentaire.
2. Vérifier entrées, résultats, absence, erreurs et effets promis. Préciser si nécessaire création ou remplacement, moment du succès, ordre, atomicité, idempotence et concurrence ; ne pas exiger ces garanties sans besoin.
3. Confronter ces promesses aux usages : une capacité supposée par le consommateur doit être définie au contrat. Une signature ou une annotation ne démontre pas une garantie sémantique.
   Lire le contrat dans l’ensemble de ses sources applicables : une garantie explicite dans la documentation du projet n’a pas à être répétée dans chaque docstring. Distinguer un silence local d’une contradiction effective. Une implémentation témoin construite pour violer le contrat documenté ne démontre pas un défaut du port ou d’un adapter absent.
4. Rechercher fuites de protocole, document de stockage ou adapter concret, sans rejeter des types ou contraintes réellement imposés par le besoin.
5. Utiliser les preuves et contrôles disponibles dans un environnement isolé et autorisé ; signaler un contrat incompatible ou une décision indispensable manquante, sans réécrire le port.

## Points ciblés Python

Contrôler le [choix ABC / Protocol](../../../references/architecture.md#contrats-python-et-dispatch) selon le besoin réel. Signaler les documents de stockage ou objets métier connus cachés derrière `dict`/`Any` ; ne pas interdire une table de correspondance réellement dynamique.

## Restitution

Appliquer le [format commun de résultat et de commentaire](../../../workflows/review-result.md).

Ne pas corriger le code ni lancer le prochain agent. Le workflow décide du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
