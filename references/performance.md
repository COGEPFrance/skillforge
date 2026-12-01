# Performance et scalabilité

## Besoin et charge applicables

- Rechercher dans les contrats et la documentation du projet les volumes, tailles/distributions de données, cadence et concurrence supportés, chemins critiques et budgets pertinents : latence, débit utile, ressources ou délai de traitement. Identifier les objectifs réellement engagés, leur source et les configurations concernées ; ne pas inventer de seuil universel.
- Distinguer revue préliminaire et validation finale. Adapter les preuves au changement : pas de campagne de charge systématique pour un helper local, mais pas de certification d’un objectif mesuré sans preuve correspondante.

## Chemin complet et ressources

- Suivre requêtes, parcours, appels distants, transformations et sérialisation jusqu’au résultat et aux effets requis, y compris traitements différés et dépendances. Comparer un travail équivalent : moins de lignes traitées, erreurs ignorées ou données abandonnées ne constituent pas une accélération acceptable.
- Examiner la croissance des coûts aux volumes supportés : requêtes par élément, parcours imbriqués, copies et matérialisation de collections. Relier le risque à un chemin effectivement utilisé ; une préférence de style, l’asymptotique seule ou un microbenchmark déconnecté de la charge ne suffisent pas à établir un défaut de performance.
- Vérifier les bornes utiles des chargements, pages, lots, concurrence, pools et files. Une boucle paginée qui conserve toutes les pages peut rester non bornée en mémoire ; un petit lot ne prouve pas que le traitement est complet. Ne pas imposer streaming, cache ou parallélisme lorsqu’un traitement simple satisfait les engagements.
- Distinguer latence individuelle, débit de travail terminé avec succès, charge offerte et accumulation. L’asynchronisme et le lancement de tâches ne prouvent ni leur achèvement ni un meilleur débit. Examiner attente, saturation et transfert d’un goulot vers une dépendance, selon le périmètre.
- Prendre en compte le coût d’observabilité, le cache et le travail supplémentaire lorsque pertinents. Une optimisation doit préserver les garanties du projet ; ne pas sacrifier responsabilités, lisibilité ou testabilité pour un gain supposé.

## Mesures et comparaison

- Relier chaque résultat à sa révision, son scénario exécutable, ses données, versions, configuration et environnement. Identifier ce que la mesure compte : réponse, succès complet, erreur, temps CPU ou durée écoulée. Des nombres présentés dans un rapport ne constituent pas à eux seuls une preuve d’exécution.
- Comparer à l’objectif et, lorsqu’une régression ou un gain est annoncé, à une référence dans des conditions comparables. Examiner taille/contenu des entrées, travail produit, matériel, dépendances, instrumentation et état des caches. Distinguer froid/chaud si leur différence compte ; ne pas comparer leur effet comme un gain du code.
- Conserver les échantillons et considérer variabilité, répétitions et agrégations adaptées à l’engagement ; une valeur isolée ou une moyenne ne prouve pas un objectif de percentile. Ne pas imposer de percentile ou de protocole statistique sans rapport avec le besoin.
- Un contrôle déterministe du nombre de requêtes, du volume traité ou d’une borne de lots peut suffire pour la propriété examinée. Il ne prouve pas une latence, une consommation mémoire en octets ou une capacité de production non mesurée. Ne pas ajouter de seuil temporel fragile à un test unitaire pour remplacer une vraie mesure.
- Exécuter seulement des contrôles autorisés, bornés et isolés ; arrêter si la limite prévue est atteinte. Pas de test de charge, allocation massive, saturation de pool ou mutation de production implicite. Distinguer résultat du produit et incapacité du banc de test à reproduire l’environnement requis.

## Conclusion et limites

Relier chaque constat à un scénario, une preuve et un effet concret sur un engagement applicable. Une violation peut être démontrée statiquement ou par un petit contrôle local ; pas besoin de saturer un système pour établir une absence de borne contractuelle. Une optimisation pressentie reste une hypothèse tant que son effet n’est pas établi.

`PASS` porte uniquement sur les garanties suffisamment vérifiées pour la phase. L’absence de budget chiffré n’interdit pas toute validation ; préciser alors les propriétés examinées et ne pas certifier gain, latence ou scalabilité. `FAIL` exige un défaut démontré ; `BLOCKED` correspond à une preuve indispensable manquante pour l’objectif demandé, avec ce qui permettrait de reprendre. Une comparaison biaisée ne prouve pas que le code est lent : signaler la preuve insuffisante sans inventer de régression.

Articuler les constats avec tests, résilience, observabilité et cohérence des données : regrouper les mêmes causes sans transformer cette revue en audit complet de ces domaines. La référence peut aussi guider la production d’instrumentation ; mesurer les signaux utiles ne garantit pas à lui seul un objectif de performance.
