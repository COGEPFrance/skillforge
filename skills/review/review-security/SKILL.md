---
name: review-security
description: "Examiner les risques de sécurité atteignables : frontières de confiance, identité et autorisations, flux sensibles, exposition et dépendances applicables. Produire une revue spécialisée sans corriger les fichiers."
---

# review-security

## Périmètre et risques

Appliquer la [méthode commune](../../../references/review-method.md).
Identifier révision, périmètre projet ou changement et phase préliminaire ou
finale. Partir des données/opérations protégées, acteurs, points d'entrée et
frontières de confiance du projet. Distinguer une entrée contrôlée par l'acteur
d'une donnée de serveur fiable ; ne pas inventer d'exposition distante ou exiger
une authentification pour toute fonction interne ou ressource volontairement publique.

Lire les sections pertinentes de [security](../../../references/security.md) :
identité/autorisations pour les accès, flux pour les entrées sensibles, exposition
et privilèges selon les données, dépendances et configuration lorsque concernées.
Réutiliser le socle retenu ; Arclith s'applique seulement si choisi par le projet.

## Examen

1. Suivre l'origine fiable de l'identité, puis la décision sur l'action, la
   ressource et le tenant concernés jusqu'à l'exposition ou l'effet. Vérifier
   les chemins secondaires réellement présents : lots, exports, messages ou
   autres entrées pouvant contourner un contrôle.
2. Examiner identité absente/invalide, droits insuffisants, autre propriétaire
   ou tenant et erreur du contrôle. Vérifier refus, configuration effective et
   absence de mutation ou donnée protégée divulguée après refus. Un contrôle
   après effet peut être trop tardif même si la réponse indique une erreur.
3. Suivre les entrées non fiables après validation/normalisation jusqu'aux usages
   sensibles : requêtes, commandes, chemins, destinations réseau, désérialisation
   ou sorties interprétées lorsqu'ils existent. Vérifier protections adaptées au
   contexte et limites nécessaires avant usage ; un type valide ne suffit pas.
4. Suivre secrets et données protégées dans réponses, erreurs, logs, caches,
   fichiers, artefacts et intégrations concernés. Examiner privilèges effectifs
   des comptes/composants selon leurs besoins, sans inventaire hors périmètre.
5. Vérifier versions réellement livrées, avis de sécurité applicables et
   conditions d'exposition. Examiner signature, chiffrement et TLS lorsque le
   projet en dépend. Une alerte demande contextualisation ; l'absence d'alerte
   ou un scan vert ne démontre pas une sécurité globale.
6. Établir chaque défaut avec entrée/acteur, chemin et impact de confidentialité,
   intégrité ou disponibilité. Utiliser les contrôles locaux utiles et autorisés,
   en construisant ou faisant varier des entrées synthétiques pour les cas
   autorisés et refusés, sans modifier les sources examinées ni la production ;
   conserver preuves et limites.

## Preuves et frontières

Distinguer lecture de code, test fonctionnel, résultat d'outil et garantie du
fournisseur. Un défaut peut être établi sans exploitation destructive ni preuve
de concept exécutée : avis applicable, version et chemin peuvent suffire.
Ne pas imposer un scan réseau, une installation ou un accès externe hors tâche.
Utiliser données synthétiques et ressources de test autorisées ; ne pas recopier
de secret réel dans les rapports.

Signaler tout défaut directement démontré, puis transmettre les contrôles
complémentaires à observabilité, configuration, résilience, cohérence ou delivery,
sans présumer leurs résultats. Ne pas transformer la review en audit général.

## Restitution

Appliquer le [format commun](../../../workflows/review-result.md) : `PASS`,
`FAIL` ou `BLOCKED`, risques/scénarios examinés, preuves, limites et corrections
attendues. Une violation applicable démontrée donne `FAIL` ; une décision ou
preuve indispensable inaccessible donne `BLOCKED`. Les hypothèses non établies
restent qualifiées ; une absence de fournisseur seule n'est pas un défaut.
`PASS` porte uniquement sur le périmètre et les garanties examinés. En phase
préliminaire, réserver les preuves dépendant d'artefacts ou d'un environnement absent.

Ne pas corriger les fichiers ni lancer le prochain agent. Le workflow décide
du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
