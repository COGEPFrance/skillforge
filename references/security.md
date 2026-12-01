# Sécurité

## Acteurs, actifs et frontières

Identifier données et opérations protégées, acteurs et entrées réellement
exposées : API, messages, fichiers, commandes ou intégrations selon le projet.
Préciser ce que l'acteur contrôle et ce qui provient d'une source fiable. Un
transport interne ne garantit pas la fiabilité des données reçues ; inversement,
ne pas traiter tout argument interne comme une identité fournie par un attaquant.
Une ressource explicitement publique n'exige pas un contrôle d'accès inventé.

Intégrer ces exigences dès la production, puis approfondir la revue spécialisée.
Réutiliser les mécanismes du socle choisi, en vérifiant activation, configuration
et chemin effectif ; Arclith seulement lorsqu'il est retenu par le projet.

## Identité et autorisations

Distinguer preuve d'identité et droit d'effectuer une action sur une ressource.
Suivre l'origine de l'identité et des attributs de confiance : rôle, tenant ou
propriétaire déclarés par le client ne deviennent pas fiables par leur seul type.
Examiner vérification de signature, expiration ou autre mécanisme d'identité
si le protocole et le composant en portent la garantie.

Vérifier la décision au bon périmètre : action, objet, tenant, propriétaire et
état métier selon le contrat. Une autorisation sur un type d'objet ne donne pas
accès à tous ses objets. Suivre lectures, écritures et exposition des données ;
un refus après écriture ou réponse partielle peut déjà violer la protection.

Parcourir les voies effectives, dont lots, exports, caches et messages concernés.
Une UI ou un middleware présent ne prouve pas sa couverture sur un autre chemin.
Pour une opération protégée, l'absence de décision ou l'échec du contrôle ne
constitue pas par défaut une autorisation ; examiner la politique prévue,
y compris les refus et l'absence d'effets résiduels.

## Entrées jusqu'aux usages sensibles

Suivre décodage, normalisation et validation jusqu'à la représentation réellement
utilisée. Vérifier syntaxe, sens, champs modifiables et limites de taille/coût
pertinentes avant l'opération qui en dépend, y compris parsing si nécessaire.

Une validation de modèle ne remplace ni autorisation ni protection du point
d'usage. Selon le composant, examiner paramètres de requête, API de commande,
confinement de chemin, destination réseau ou encodage de sortie adapté au
contexte. Des métacaractères peuvent être légitimes dans les données : une
interdiction générique ne démontre pas la sûreté d'une requête ou d'un affichage.
Ne rechercher injections, traversée de chemin, redirection, désérialisation
ou autres familles que lorsqu'un flux atteignable du périmètre les concerne.

## Exposition et privilèges

Suivre secrets, jetons et données protégées dans réponses, erreurs, télémétrie,
caches, fichiers et artefacts. Un champ supprimé d'un JSON peut encore sortir
via une exception ou un objet complet. Comparer les champs exposés au contrat ;
les détails de consultation des signaux relèvent aussi de l'[observabilité](observability.md).

Vérifier les privilèges nécessaires des identités techniques, accès aux fichiers,
services et intégrations concernés ; examiner les réglages réellement utilisés,
pas seulement leurs valeurs par défaut. Ne pas ajouter de secret aux exemples,
tests ou rapports : employer des marqueurs synthétiques clairement identifiés.

## Dépendances et configuration sensible

Identifier version réellement livrée, dépendance directe/transitive, source de
l'avis et conditions d'exposition. Pour une vulnérabilité réelle, vérifier les
informations actuelles auprès de sources officielles disponibles ; conserver
version, date et limites d'accès. Un nom de paquet, un numéro d'alerte ou un
scan vert ne suffit pas à conclure. Une condition non reproduite localement
n'annule pas un avis applicable ; aucune exploitation active n'est nécessaire
lorsque les preuves établissent déjà le défaut.

Distinguer correctif permanent, mitigation démontrée et acceptation de risque
explicitement décidée par le responsable du projet. Ne pas inventer cette
acceptation ou ignorer silencieusement une alerte. Examiner signature, clés,
chiffrement ou vérification TLS quand le contrat en dépend, en réutilisant les
mécanismes adaptés plutôt qu'inventer une procédure cryptographique.

## Preuves et portée

Relier chaque constat à un acteur/entrée, un chemin et un impact explicite.
Comparer cas autorisé, refusé, autre ressource/tenant et erreur de contrôle
lorsqu'applicables. Observer données retournées et effets, pas seulement le
statut de réponse. Distinguer preuve statique, contrôle local, scan et validation
de fournisseur ; conserver incertitudes et prérequis sans faux résultat.

Les contrôles restent dans l'environnement de test autorisé, bornés et sans
mutation de production. Une revue ne vaut pas autorisation de scan ou d'essai
sur un système externe. Un fournisseur absent peut bloquer sa garantie, sans
invalider les garanties indépendantes ni masquer un défaut déjà établi.
Ne jamais attribuer une garantie globale de sécurité à une revue partielle.

## Approfondissements ciblés

Les contrats du projet guident l'application ; ces sources complètent les
contrôles concernés sans imposer une checklist entière :

- [OWASP — Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP — Input Validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [OWASP — Vulnerable Dependency Management](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html)
