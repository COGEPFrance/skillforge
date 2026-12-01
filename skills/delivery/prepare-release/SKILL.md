---
name: prepare-release
description: "Préparer la version et les artefacts de release d’un changement validé."
---

# prepare-release

## Références

Lire les sections pertinentes de ces références pour le changement ; elles portent les critères communs à la production et à la revue.

- [delivery](../../../references/delivery.md)
- [compatibility](../../../references/compatibility.md)

## Exécution

1. Identifier conventions de version, contenu depuis la dernière release et consommateurs affectés.
2. Préparer notes, version, dépendances et migrations nécessaires à partir du changelog précis : changements concrets, corrections, incompatibilités et PR associées. Déplacer les entrées non publiées vers la version livrée lors de la release effective, sans annoncer de garanties non validées.
3. Vérifier le contenu de l’artefact préparé et rattacher ses preuves à la source/version/construction identifiées ; ne pas substituer les tests du checkout à ceux du paquet lorsque sa composition est en jeu. Préciser reprise et risques ; conserver version/tag et notes comme proposés tant qu’ils ne sont pas publiés.
4. Avant toute publication explicitement autorisée après `PASS` de `review-delivery`, appliquer le [passage à l’action](../../../references/delivery.md#passage-de-la-préparation-à-laction) : revérifier source, artefact, cible et état distant pertinent. Arrêter sur un écart, puis vérifier les objets effectivement publiés avant de l’annoncer.

## Résultat et passage de relais

Version et notes proposées, contenu et prérequis ; publication seulement si autorisée.

Transmettre les fichiers concernés, vérifications réellement exécutées, limites et prérequis manquants à `review-delivery`. Un prérequis indispensable manquant bloque la tâche ; ne pas annoncer une réussite partielle comme validation complète.

Respecter la phase et le périmètre du [parcours de production](../../../workflows/production-sequences.md). Ne pas enchaîner une publication ou une modification externe non autorisée.
