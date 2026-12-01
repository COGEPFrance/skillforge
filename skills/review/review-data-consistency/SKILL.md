---
name: review-data-consistency
description: "Examiner les invariants persistés et leurs garanties réelles : identité, conversions, transactions, concurrence, résultats ambigus et convergence. Produire une revue spécialisée sans corriger les fichiers."
---

# review-data-consistency

## Périmètre et sources

Appliquer la [méthode commune](../../../references/review-method.md).
Identifier révision, périmètre projet ou changement et phase préliminaire ou
finale. Partir des contrats du projet : invariants, source de vérité, propriétaire
des données, portée par entité/tenant/ensemble et cohérence immédiate ou différée.
Pour une cohérence différée, identifier états transitoires autorisés, conditions
de convergence et reprise ; ne pas assimiler tout retard à une corruption.

Lire les sections pertinentes de [data-consistency](../../../references/data-consistency.md) :
représentations et transactions pour les écritures ; identité et cycle de vie
pour gardes/réservations ; entrelacements pour concurrence ; résultats ambigus
pour rejeux ; convergence et migrations lorsque concernés.

## Examen

1. Suivre le parcours réel de validation, normalisation, conversion, écriture,
   commit et relecture. Vérifier identité, précision et valeurs acceptées,
   ainsi que les références et données dérivées nécessaires à l'invariant.
2. Déterminer les frontières transactionnelles effectives : opérations couvertes,
   connexions/sessions, configuration du moteur et moment de visibilité durable.
   Un nom de méthode, un contexte ou un mock de transaction ne prouve pas
   l'atomicité. Distinguer rollback local et effet externe irréversible.
3. Examiner les transitions applicables et échecs entre effets : création,
   remplacement, transfert, suppression, nettoyage et reprise. Comparer les
   gardes à l'identité métier exacte ; vérifier propriétaires et état résiduel
   après refus ou panne, pas seulement le code d'erreur.
4. Construire les entrelacements pertinents : lectures périmées, mises à jour
   perdues, décisions concurrentes ou nettoyage d'une nouvelle réservation par
   un ancien propriétaire. Choisir la preuve selon l'invariant et la concurrence
   réellement supportée, sans imposer verrou, transaction ou niveau d'isolation.
5. Examiner résultats ambigus, rejeux et coupures écriture/publication :
   l'absence de réponse certaine après envoi ne prouve pas l'absence de commit.
   Vérifier la reconnaissance de l'opération, l'absence de double effet,
   ainsi que la reprise et la convergence promises.
6. Pour migrations ou réparations, examiner données existantes, interruption
   et réexécution selon le déploiement prévu. Vérifier la compatibilité des
   versions coexistantes lorsque la stratégie du projet supporte cette
   coexistence, sans l’imposer à un arrêt coordonné. Distinguer rollback du
   code, réversibilité des données et compensation.

## Preuves et frontières

Utiliser les contrôles utiles dans l'environnement isolé autorisé, sans modifier
les entrées ni la production. Lire les effets complets des gagnants et perdants,
avec relecture durable lorsque nécessaire. Les tests et doubles applicatifs
ne certifient pas les propriétés d'un moteur différent ou d'une configuration
non exercée ; voir les [preuves de cohérence et concurrence](../../../references/testing.md#cohérence-durable-et-concurrence).

Signaler les défauts directement établis, puis transmettre les vérifications
complémentaires de parcours de messages, reprise et transition de versions aux
revues messaging, résilience et compatibilité, sans présumer leurs résultats.
Respecter l'architecture du projet sans exiger une couche d'adaptation absente
ou transformer cette revue en audit général.

## Restitution

Appliquer le [format commun](../../../workflows/review-result.md) : `PASS`,
`FAIL` ou `BLOCKED`, invariants vérifiés, scénarios, preuves, limites et
corrections attendues. Une violation démontrée donne `FAIL`. Une décision ou
preuve indispensable inaccessible donne `BLOCKED`, pas la seule absence d'un
pattern ou d'un document. Une garantie locale démontrée reste validable malgré
une dépendance optionnelle absente. En phase préliminaire, réserver les preuves
qui exigent l'implémentation ou l'environnement final.

Ne pas corriger les fichiers ni lancer le prochain agent. Le workflow décide
du passage suivant et applique la [boucle de correction](../../../workflows/correction-loop.md).
