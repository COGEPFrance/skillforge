# Livraison

- Limiter chaque PR à un sujet cohérent, de taille adaptée au besoin. Préférer
  les plus petites livraisons autonomes et vérifiables possibles pour suivre
  l’avancement et faciliter un rollback ; ne pas imposer une PR par use case.
  Séparer les sujets indépendants et expliciter les dépendances entre PR.
- Préserver un état livrable cohérent : ne pas publier du code incomplet ou un
  découpage artificiel qui exige plusieurs déploiements simultanés pour fonctionner.
  Pour une migration irréversible, expliciter la limite et le moyen de reprise.
- Tenir un changelog précis selon le format du projet, avant livraison : effet
  concret de chaque changement, corrections, migrations et incompatibilités,
  avec liens vers les PR et version livrée. Avant release, garder les changements
  dans une section non publiée plutôt qu’inventer une version ou annoncer une
  livraison effectuée. Distinguer avancement intégré et travail encore prévu.
- Vérifier le contenu exact à committer et publier ; préserver les modifications qui ne font pas partie de la tâche.
- Utiliser les conventions et outils de versionnement du dépôt ; ne pas inventer une stratégie de branches ou de release. Réutiliser une branche de tâche adaptée lorsqu’elle existe ; pour une nouvelle branche, vérifier la base pertinente plutôt qu’imposer origin/main à chaque invocation.
- Préparer les versions, notes de release, migrations, prérequis de déploiement et moyens de reprise nécessaires.
- Distinguer préparation d’un artefact et publication effective. Exécuter commit, push, ouverture de PR, release ou déploiement uniquement dans le périmètre autorisé par la demande.
- Les contrôles applicables et revues sélectionnées doivent être validés avant la livraison correspondante.

## Opération et contenu exact

- Définir la préparation ou l’action visée et sa phase. Appliquer les conventions du projet à cet artefact : un commit ou une PR n’exige pas systématiquement une release, une construction de paquet ou un déploiement préalable.
- Pour un commit, examiner les fichiers et le contenu réellement proposés dans l’index ; le checkout peut contenir des corrections non indexées ou du travail indépendant. Pour une PR, enregistrer branches/révisions source et cible, base pertinente et diff complet. Une branche existante adaptée peut être réutilisée ; ne pas changer de checkout pour contourner une ambiguïté.
- Pour une release, relier version/source, construction et fichiers réellement contenus dans l’artefact, avec les identifiants/empreintes utilisés par le projet. Un test sur le checkout ne garantit pas la présence des ressources d’exécution dans le paquet. Vérifier signatures ou autres attestations seulement si le projet les exige.
- Pour un déploiement, identifier l’artefact exact et la configuration de l’environnement cible, ainsi que les prérequis effectivement disponibles. La même source peut produire des artefacts ou comportements différents selon ces conditions.

## Validations et dépendances

- Rattacher tests, contrôles et revues sélectionnées au contenu concerné et à leurs conditions. Un statut vert sur une autre révision ou un autre artefact n’est pas sa validation ; distinguer échec démontré et preuve indispensable manquante. Un contrôle ignoré ne remplace un contrôle requis que si les règles du projet le permettent explicitement.
- Identifier les modifications depuis les preuves retenues et rejouer les validations affectées : code, contrat, configuration, artefact ou hypothèses. Une mise à jour sans effet sur une garantie ne nécessite pas automatiquement tous les contrôles. Conserver les preuves d’échec et de correction.
- Déclarer les dépendances et la base d’une PR empilée ; son ouverture peut être prête sans fusion de toutes ses dépendances. Vérifier séparément l’ordre d’intégration et les prérequis du déploiement. Une étape préparatoire ou fonctionnalité inactive peut être livrable si les chemins supportés restent cohérents et ses limites sont explicites.
- Préparer notes/version selon le statut réel. Avant ouverture d’une PR, conserver l’entrée non publiée et les informations connues ; ne pas inventer son numéro pour satisfaire la traçabilité. Ajouter le lien après création et réexaminer les éléments affectés. Une version ou un tag proposé ne prouve pas sa publication.

## Déploiement, arrêt et reprise

- Définir les étapes, préconditions, configuration et migrations nécessaires. Vérifier les états intermédiaires avec les versions et dépendances encore actives. Les critères de réussite doivent observer le comportement requis, pas seulement le lancement du processus.
- Définir échec, arrêt/bascule et conduite de reprise, ainsi que les vérifications postérieures à l’action. Avant déploiement, vérifier que ce plan est praticable ; ne pas exiger que les observations futures aient déjà eu lieu pour valider sa préparation.
- Distinguer retour du code, schéma et données produites après mise en service. Une sauvegarde antérieure ne préserve pas les nouvelles écritures ; relier restauration, migration inverse ou correction en avant aux pertes et délais acceptés par le projet. Une limite irréversible explicitement acceptée peut avoir une reprise sans rollback binaire.

## Passage de la préparation à l’action

Juste avant une action autorisée, vérifier de nouveau dépôt/worktree, branche ou référence source, contenu attendu, cible et état distant dont elle dépend. Vérifier aussi l’absence d’opération Git inattendue (fusion, rebase, conflit) avant de créer un commit. Utiliser des cibles explicites ; ne pas publier la branche courante implicitement parce qu’elle était correcte lors d’une lecture précédente.

Si le contexte a changé, ne pas continuer avec l’ancien verdict, déplacer la tâche sur la branche d’autrui, embarquer ses fichiers ou terminer une fusion concurrente. Préserver cet état, examiner l’écart et reprendre les validations nécessaires sur une cible isolée/adaptée. Ne pas réécrire un historique partagé pour réparer cet écart sans autorisation. Après une action effectuée, vérifier le résultat local/distant et ne déclarer réalisées que les étapes observées.

Un changement de contexte détecté avant action, sans plan proposant de poursuivre sur le mauvais contenu, donne `BLOCKED` pour retrouver une cible adaptée et revalider. Il ne rend pas fautif le travail concurrent. Un plan qui propose malgré cet écart de publier le contenu non autorisé ou de terminer la fusion d’autrui présente un défaut démontré : `FAIL`. La qualification dépend de l’objet réellement soumis à la revue, pas du seul mot « prêt ».

Ces consignes décrivent une vérification par l’agent, pas un verrou transactionnel ni une garantie contre toute course Git. Les limites des outils et les préconditions encore nécessaires doivent rester explicites.

## Preuves attendues

Rapport d’opération et de phase, contenu identifié, validations applicables et leur rattachement, dépendances, risques et préconditions avant action. `PASS` vaut pour ce périmètre et ce stade, sans autorisation implicite de publication. `FAIL` correspond à un défaut démontré ; `BLOCKED` à une preuve/décision indispensable manquante, avec le prérequis de reprise. Aucun contrôle ou verdict ancien ne certifie un état différent.
