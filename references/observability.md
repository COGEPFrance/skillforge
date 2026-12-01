# Observabilité

## Questions utiles et signaux retenus

Partir des questions d'exploitation et du contrat : opération échouée, dépendance
indisponible, travail bloqué, débit, accumulation ou latence. Identifier le signal
et la consultation qui permettent d'y répondre. Choisir logs structurés,
métriques ou traces selon le besoin, sans imposer les trois à tout projet ni
inventer dashboard, alerte ou SLO absent des exigences.

Réutiliser les mécanismes réellement retenus par le projet. Si Arclith est choisi,
vérifier sa version et son instrumentation disponible ; suivre autrement le
socle du projet. Une capacité de framework n'établit pas son activation effective.

## Parcours et sémantique

Suivre initialisation, configuration active, niveaux, filtres, handlers,
processors/exporteurs et cycle de vie sur le point d'entrée réel. Vérifier les
signaux effectivement produits ; un test qui contourne ce câblage ne le prouve pas.

Relier événement, niveau et attributs aux transitions : tentative, opération
logique, acceptation, effet réussi, erreur, annulation, retry et abandon. Un
événement de succès dans un finally peut raconter un résultat faux. Pour les
métriques, préciser unités, fenêtre, dénominateur, instant de mesure et comptage
par tentative ou opération selon le contrat ; vérifier jauges et capacité après
échec/annulation. Le nom de la métrique ne suffit pas à démontrer sa justesse.

## Contexte et isolation

Propager corrélation ou liens de traces entre appels, messages, traitements
différés et tentatives selon le modèle du projet. Distinguer identité logique,
tentative et span lorsque nécessaire, sans imposer une trace globale unique.
Examiner deux traitements entrelacés : contexte partagé, réutilisé ou non nettoyé
peut attribuer les signaux à la mauvaise opération, voire mélanger des tenants.
Restaurer le contexte possédé même sur erreur ou annulation.

## Exposition et coût

Suivre messages, champs structurés, exceptions, URL, headers, attributs de spans
et dimensions de métriques selon les données manipulées. Un champ filtré peut
encore fuir via repr d'exception ou URL complète. Utiliser des données uniquement
synthétiques pour les scénarios de vérification exécutés. Les logs et artefacts
existants fournis ou dont l'accès est explicitement autorisé peuvent être
inspectés en lecture seule. Ne reproduire aucun secret ni contenu sensible
réel dans le rapport ou les autres restitutions : présenter les constats et,
si nécessaire, des extraits expurgés de leurs valeurs sensibles, sans modifier
les originaux. Relayer les contrôles complémentaires à la [sécurité](security.md).

Examiner les dimensions et leur domaine réel : identifiant par requête, route
brute, texte d'erreur ou entrée utilisateur peuvent créer des séries non bornées.
Comparer cardinalité, volume, coût et politiques d'échantillonnage aux exigences,
sans déduire un défaut du seul nom d'un champ. Une trace volontairement non
échantillonnée n'est pas nécessairement manquante. Éviter les collectes générales
de payloads ou données sensibles sans justification contractuelle.

## Chaîne de preuve et panne de télémétrie

Distinguer capture locale, export, ingestion distante et consultation. Un logger,
SDK ou exporteur déclaré ne prouve ni émission ni réception. Capturer les
signaux sur un succès et un échec, et cibler contexte/retries/échantillonnage
lorsque concernés. Un collecteur en mémoire ne certifie pas un backend distant.

Respecter la politique de panne du projet : une télémétrie optionnelle ne doit
pas changer le résultat essentiel promis. Examiner blocage, exceptions et
vidange des buffers à l'arrêt si ces garanties sont requises. Une vidange propre
ne promet pas livraison après SIGKILL ; ne pas inventer cette durabilité.
Une réception distante indispensable non vérifiable bloque cette validation
finale, sans masquer les preuves locales indépendantes.

## Preuves attendues

Conserver questions, scénarios, configuration effective, commandes et résultats,
avec signaux consultés et limites. Identifier la couche réellement vérifiée et
celle encore réservée. Relier chaque défaut à son effet observable plutôt qu'à
une préférence d'outil, de format ou de nommage.
