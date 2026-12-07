# Rapport · Projet TP dirigé LocaPro

**Étudiant :** denou

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 locations confirmées pour 10 unités et 50 clients simultanés, 40 refus, parc à 0 (aucune surréservation). Table large : 18 colonnes d'attributs, 82,1 % de cases vides. Recherche à 3 critères : 2,665 ms (table large) contre 3,467 ms (EAV, 3 jointures). | Le modèle, pas la vitesse : en table large, plus de quatre cases sur cinq sont vides et une nouvelle famille d'équipements oblige à ajouter des colonnes ; en EAV, chaque critère coûte une jointure à écrire. | Un document MongoDB porte les attributs propres à chaque équipement et se lit d'un bloc : pas de colonnes vides, pas de jointures. |
| 2 | MongoDB | Location naïve : 32 locations confirmées pour 10 unités (surréservation), contre 10 avec la version atomique. Lecture d'une fiche : p95 de 0,597 ms avec 1 client et 1,118 ms avec 16, pour 21 767 lectures par seconde. | Pas de lenteur absolue (moins de 2 ms), mais la latence monte avec le nombre de clients : chaque lecture passe par le serveur et ses index alors que la fiche n'a pas changé, et les paniers éphémères resteraient dans la base. | Redis garde les fiches en mémoire et répond en moins d'une milliseconde, et son expiration efface seule les paniers abandonnés. |
| 3 | Redis | | | |
| 4 | Cassandra | | | |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

## Vos expériences

**Étape 1 · recherche EAV avec 1 à 4 critères.** J'ai mesuré la même recherche de perceuses (type, sans fil, tension d'au moins 18 V, percussion, moins de 30 € par jour) en ajoutant un critère, donc une jointure, à chaque fois. Médianes : 3,278 ms (1 critère), 2,469 ms (2), 3,413 ms (3), 1,723 ms (4) ; les résultats passent de 1019 à 120. Le temps ne croît pas avec le nombre de critères : avec l'index sur (attribut, valeur), PostgreSQL absorbe ces jointures en quelques millisecondes, et un critère de plus réduit le nombre de lignes à traiter. Le coût de l'EAV n'est donc pas la durée mesurée mais la complexité : une jointure à écrire par critère, et des valeurs stockées en texte qu'il faut convertir. Cela confirme que la limite est le modèle, pas la vitesse.

**Étape 2 · de 1 à 32 clients simultanés.** J'ai relancé la lecture de fiches populaires avec 1, 2, 4, 8, 16 puis 32 clients, chacun dans son propre processus. Le p95 passe de 0,514 ms (1 client) à 0,556 ms (4), 0,713 ms (8), 1,098 ms (16) et 2,091 ms (32). Il double donc entre 8 et 16 clients : à 16 clients, il vaut 1,098 ms, au-dessus du double de 0,514 ms. Le débit monte de 2810 à 26 520 lectures par seconde, mais avec 32 fois plus de clients il n'est multiplié que par 9,4, et il ne gagne que 20 % entre 16 et 32 clients (22 109 contre 26 520) : c'est un palier. Ce qui sature, c'est probablement le processeur de ma machine, partagé entre les 32 processus clients et le serveur MongoDB [à confirmer avec le gestionnaire des tâches : CPU à ... % à 32 clients]. Chaque lecture refait le même travail (réseau, serveur, index, lecture du document) pour une fiche qui n'a pas changé, ce qui justifie un cache en mémoire.

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : intel core i7-14650HX, 16 Go RAM, Windows, Docker ≈ 7.6 Go, 50 clients simultanés (étape 1), VSCode, Opéra, explorateur de fichiers, CLion, Pycharm, Zoom, Discord, Whatsapp ouverts. Puis WSL.

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
