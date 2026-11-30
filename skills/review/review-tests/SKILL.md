---
name: review-tests
description: "Examiner si les tests prouvent les comportements attendus et détectent les régressions pertinentes. Évaluer leurs assertions, leur isolation et leurs limites sans corriger les fichiers."
---

# review-tests

## Périmètre et sources

Appliquer la [méthode commune de revue](../../../references/review-method.md).
Identifier la révision, le périmètre projet ou changement, la phase préliminaire
ou finale, les contrats et les conventions de test du projet. Examiner les tests
et suffisamment de production pour établir ce qu'ils prouvent ; ne pas élargir
la revue en audit général du code.

Lire les sections pertinentes de [testing](../../../references/testing.md) :
preuves et non-régression pour tout examen ; mocks et fixtures pour Python ;
cohérence durable pour les écritures et la concurrence ; couverture et CI si
ces garanties font partie du périmètre.

## Examen

1. Relier comportements, risques, erreurs et frontières pertinents aux scénarios
   et assertions. Signaler une lacune par un scénario concret et son effet,
   sans exiger tous les niveaux de tests pour chaque changement.
2. Vérifier que le test détecterait un défaut du comportement annoncé : entrées
   discriminantes, résultat ou état attendu indépendant du calcul testé,
   refus et absence d'effets indus. Une exécution verte, une interaction avec
   un mock ou une ligne couverte ne suffisent pas.
3. Suivre le chemin réellement exécuté : composant testé réel, bon symbole
   remplacé, doubles limités aux dépendances. Distinguer unité, intégration,
   contrat et parcours complet ; réserver les garanties que le niveau choisi
   ne démontre pas. Un assemblage manuel ne prouve pas le vrai point d'entrée.
4. Examiner l'isolation et la reproductibilité : fixtures et état partagé,
   ordre, hasard, horloge, concurrence, ressources et nettoyage même sur échec.
   Démontrer le risque concret ; ne pas imposer une organisation de fichiers,
   un outil ou une technique de double indépendamment des conventions applicables.
5. Exécuter les contrôles utiles dans l'environnement isolé autorisé et garder
   commandes et résultats. Un contre-exemple ou une variation d'ordre peut
   étayer un constat ; ne pas modifier les entrées ni lancer une campagne de
   mutation systématique. Distinguer échec du produit, défaut du test et
   dépendance indisponible. Lire les assertions même si la suite passe.

## Preuves et règles du projet

Vérifier les régressions et représentations acceptées pertinentes, ainsi que
l'état durable complet pour les garanties de transaction et de concurrence.
Pour l'asynchrone, distinguer appel et attente effective. Les mocks et fakes
suivent les conventions explicites du projet ; sans règle, juger fidélité,
isolation et capacité à détecter un défaut, sans interdiction universelle.

Appliquer le seuil de couverture et le périmètre définis par le projet ; ne pas
inventer un seuil universel. Vérifier exclusions, commandes et mesures de la
révision examinée lorsque nécessaires. Une couverture élevée ne compense pas
un invariant non vérifié ; une métrique absente n'est pas un défaut en soi.
Séparer les preuves métier et techniques si leur agrégation masque un risque.

## Restitution

Appliquer le [format commun](../../../workflows/review-result.md), avec les
scénarios prouvés, lacunes, commandes, limites et corrections attendues.
Un défaut de test démontré ou un scénario indispensable non protégé donne
`FAIL`. Une preuve ou décision indispensable inaccessible donne `BLOCKED` ;
une dépendance optionnelle absente ne bloque pas les garanties indépendantes.
Une revue préliminaire peut donner `PASS` sur sa structure et ses assertions,
en réservant explicitement les preuves exigeant du code encore absent.

Ne pas corriger les fichiers ni lancer le prochain agent. Le workflow décide
du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
