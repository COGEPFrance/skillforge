---
name: review-tests
description: "Examiner si les tests prouvent les comportements attendus et détectent les régressions pertinentes. Évaluer leurs assertions, leur isolation et leurs limites sans corriger les fichiers."
---

# review-tests

## Périmètre et sources

Appliquer la [méthode commune de revue](../../../references/review-method.md).
Identifier la révision, le périmètre projet ou changement, la phase préliminaire
ou finale, les contrats, les règles communes et les conventions de test
compatibles du projet. Examiner les tests et suffisamment de production pour
établir ce qu'ils prouvent ; ne pas élargir la revue en audit général du code.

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
   Démontrer le risque concret ; respecter les règles communes et les conventions
   compatibles du projet sans imposer une organisation de fichiers ou un outil
   supplémentaire sans besoin.
5. Exécuter les contrôles utiles dans l'environnement isolé autorisé et garder
   commandes et résultats. Un contre-exemple ou une variation d'ordre peut
   étayer un constat ; ne pas modifier les entrées ni lancer une campagne de
   mutation systématique. Distinguer échec du produit, défaut du test et
   dépendance indisponible. Lire les assertions même si la suite passe.

## Preuves et règles applicables

Vérifier les régressions et représentations acceptées pertinentes, ainsi que
l'état durable complet pour les garanties de transaction et de concurrence.
Pour l'asynchrone, distinguer appel et attente effective. Pour les nouveaux TU
Python, appliquer les [règles communes de mocks et fixtures](../../../references/testing.md#tests-unitaires-python) :
dépendances simulées par mocks, sans créer ni réutiliser de fakes. Un fake
préexistant hors du périmètre modifié ne déclenche pas une migration générale ;
vérifier aussi fidélité, isolation et pouvoir de détection des doubles.

Appliquer la [couverture commune](../../../references/testing.md#contrôles-darchitecture-et-couverture) :
80 % minimum, 90 % visés sur le périmètre non exclu, ou le seuil supérieur du
projet. Une quality gate inférieure ne supprime pas cet objectif. Vérifier
exclusions, commandes et mesures de la révision examinée lorsque nécessaires ;
une couverture élevée ne compense pas un invariant non vérifié. Une mesure
indispensable indisponible reste une limite de validation, sans résultat inventé.
Appliquer la [séparation métier et intégration en CI](../../../references/testing.md#tests-métier-et-intégration-en-ci) :
suite et job métier dédiés sans base ni réseau, couverture métier affichée
séparément et intégration sur infrastructure et données dédiées.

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
