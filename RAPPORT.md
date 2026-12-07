# Rapport · Projet TP dirigé LocaPro

**Étudiant :** denou

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 locations confirmées pour 10 unités et 50 clients simultanés, 40 refus, parc à 0 (aucune surréservation). Table large : 18 colonnes d'attributs, 82,1 % de cases vides. Recherche à 3 critères : 2,665 ms (table large) contre 3,467 ms (EAV, 3 jointures). | Le modèle, pas la vitesse : en table large, plus de quatre cases sur cinq sont vides et une nouvelle famille d'équipements oblige à ajouter des colonnes ; en EAV, chaque critère coûte une jointure à écrire. | Un document MongoDB porte les attributs propres à chaque équipement et se lit d'un bloc : pas de colonnes vides, pas de jointures. |
| 2 | MongoDB | | | |
| 3 | Redis | | | |
| 4 | Cassandra | | | |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

## Vos expériences

**Étape 1 · recherche EAV avec 1 à 4 critères.** J'ai mesuré la même recherche de perceuses (type, sans fil, tension d'au moins 18 V, percussion, moins de 30 € par jour) en ajoutant un critère, donc une jointure, à chaque fois. Médianes : 3,278 ms (1 critère), 2,469 ms (2), 3,413 ms (3), 1,723 ms (4) ; les résultats passent de 1019 à 120. Le temps ne croît pas avec le nombre de critères : avec l'index sur (attribut, valeur), PostgreSQL absorbe ces jointures en quelques millisecondes, et un critère de plus réduit le nombre de lignes à traiter. Le coût de l'EAV n'est donc pas la durée mesurée mais la complexité : une jointure à écrire par critère, et des valeurs stockées en texte qu'il faut convertir. Cela confirme que la limite est le modèle, pas la vitesse.

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : intel core i7-14650HX, 16 Go RAM, Windows, Docker ≈ 7.6 Go, 50 clients simultanés (étape 1), VSCode, Opéra, explorateur de fichiers, CLion, Pycharm, Zoom, Discord, Whatsapp ouverts.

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
