# Documentation

## Public, tâche et périmètre

- Définir le public, la tâche et le résultat attendu depuis le besoin et les conventions du projet. Distinguer installation, développement, configuration, exploitation et migration seulement quand ces usages sont concernés. Adapter le niveau de détail aux connaissances supposées du lecteur.
- Documenter comportements, contrats, limites, décisions et procédures utiles. Une préférence de style, une longueur ou l’absence d’une rubrique standard ne constitue pas un défaut sans effet sur la tâche ou une règle applicable.
- Produire/actualiser la documentation dans sa phase dédiée, à la place choisie dans le [parcours](../workflows/production-sequences.md). Elle peut précéder code ou tests : identifier alors les propositions et réserver la confrontation finale. Ne pas modifier code ou tests pendant cette phase ; une divergence déclenche une reprise explicite.

## Parcours utilisable

- Suivre la tâche depuis son point de départ : emplacement de travail, versions, outils et prérequis, droits/données nécessaires, ordre des étapes, commandes et entrées. Tenir compte de l’état initial annoncé, pas seulement d’un environnement déjà préparé par le reviewer.
- Vérifier le résultat observable et les étapes nécessaires en cas d’échec lorsqu’elles sont engagées par le document : comment reconnaître le succès, identifier le problème ou reprendre. Ne pas ajouter un runbook exhaustif à un exemple ciblé.
- Confronter les commandes aux interfaces et options réellement supportées, chemins, fichiers et configurations employés. Une commande correcte dans un autre répertoire ou avec un état préexistant ne valide pas le parcours promis.
- Lire les effets avant exécution. Ne pas exécuter implicitement suppression, migration irréversible, publication, installation, connexion distante ou action de production parce qu’une commande figure dans un document. Privilégier lecture statique et petits contrôles locaux autorisés ; utiliser une copie temporaire pour les sorties permises et distinguer ce qui n’a pas été exécuté.
- Identifier clairement les effets, préconditions et autorisations d’une procédure sensible. Son examen statique peut établir une affirmation fausse sans exécuter l’action. L’absence d’une exécution non autorisée ne devient pas un défaut de documentation.

## Sources, liens et conséquences du changement

- Relier chaque information à la source qui la possède et à la version visée : contrat, décision, implémentation ou preuve. En cas de divergence, déterminer l’engagement applicable ; ne pas traiter le code comme vérité absolue si un contrat requis n’est pas respecté.
- Préserver une source de vérité par information et préférer les renvois à la duplication. Vérifier destinations, ancres lorsque pertinentes et contexte/version des pages nécessaires au lecteur. Une référence doit permettre de retrouver l’information sans deviner le chemin ; distinguer lien cassé et ressource inaccessible faute d’accès ou d’environnement.
- Une duplication n’est pas automatiquement un défaut bloquant. Relever les contradictions concrètes et leur effet, puis regrouper les occurrences d’une même information obsolète. Ne pas imposer une réorganisation générale pour supprimer toute répétition utile.
- Rechercher les pages et exemples affectés par le changement, y compris valeurs par défaut, limites, formats, procédures, migrations et architecture lorsqu’ils sont concernés. Limiter cette recherche au périmètre pertinent ; une modification locale ne déclenche pas la réécriture de toute la documentation.

## Statut et preuves

Distinguer comportement observé, contrat proposé et exemple illustratif. Un exemple explicitement non exécuté ne vaut pas défaut en soi ; son contenu peut néanmoins être contredit par une source disponible. Une procédure annoncée comme vérifiée exige une preuve adaptée à sa révision et à ses conditions, sans inventer un résultat d’exécution.

En phase préliminaire, valider la clarté et la cohérence du contrat proposé, avec réserves explicites sur les garanties à vérifier ensuite. À la clôture, confronter au comportement et aux preuves disponibles ; ne pas présenter une proposition comme active ou livrée.

La revue donne `FAIL` pour une affirmation fausse ou une omission qui empêche une tâche requise, avec déclencheur et effet. Une source/preuve indispensable inaccessible donne `BLOCKED` en précisant comment reprendre ; une référence secondaire facultative ne bloque pas automatiquement le périmètre vérifié. `PASS` reste limité aux garanties établies pour la phase ; les préférences rédactionnelles restent des suggestions.

## Configuration et architecture

Pour une option ajoutée, retirée ou remplacée, confronter déclaration, alias,
validation, défaut, injection et usage effectif aux exemples d’environnement,
variables documentées, descriptions d’activation et tests de chargement/défaut.
Suivre les chemins du projet plutôt qu’imposer un fichier de settings donné.
Pour le comportement livré, ne documenter une variable que si elle est déclarée
et utilisée, avec le même défaut que le code et sans secrets. Dans une phase
documentaire antérieure au code, identifier séparément les variables et défauts
proposés ; réserver la vérification de leur déclaration et de leur usage à la
confrontation finale, sans les présenter comme actifs.

Après une évolution d’architecture ou un retrait de composant, rechercher les
noms supprimés dans le dépôt et examiner chaque occurrence. Une conception
intermédiaire ne décrit pas automatiquement l’implémentation finale ; les notes
historiques explicitement identifiées peuvent rester. Éviter la paraphrase du
code et les docstrings imposées à tout module : documenter une décision, un
invariant, une contrainte ou un comportement non évident à son endroit utile.
