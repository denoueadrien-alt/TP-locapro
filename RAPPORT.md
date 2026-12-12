# Rapport · Projet TP dirigé LocaPro

**Étudiant :** denou

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 locations confirmées pour 10 unités et 50 clients simultanés, 40 refus, parc à 0 (aucune surréservation). Table large : 18 colonnes d'attributs, 82,1 % de cases vides. Recherche à 3 critères : 2,665 ms (table large) contre 3,467 ms (EAV, 3 jointures). | Le modèle, pas la vitesse : en table large, plus de quatre cases sur cinq sont vides et une nouvelle famille d'équipements oblige à ajouter des colonnes ; en EAV, chaque critère coûte une jointure à écrire. | Un document MongoDB porte les attributs propres à chaque équipement et se lit d'un bloc : pas de colonnes vides, pas de jointures. |
| 2 | MongoDB | Location naïve : 32 locations confirmées pour 10 unités (surréservation), contre 10 avec la version atomique. Lecture d'une fiche : p95 de 0,597 ms avec 1 client et 1,118 ms avec 16, pour 21 767 lectures par seconde. | Pas de lenteur absolue (moins de 2 ms), mais la latence monte avec le nombre de clients : chaque lecture passe par le serveur et ses index alors que la fiche n'a pas changé, et les paniers éphémères resteraient dans la base. | Redis garde les fiches en mémoire et répond en moins d'une milliseconde, et son expiration efface seule les paniers abandonnés. |
| 3 | Redis | Fiche à 16 clients : 36 242 lectures par seconde et médiane de 0,344 ms depuis le cache, contre 24 271 par seconde et 0,605 ms depuis MongoDB (le p95 reste comparable : 1,009 ms contre 0,988 ms). Tarif périmé affiché pendant 10,1 s avec un cache de 10 s. Un événement de navigation pèse 38 octets dans Redis : un an d'historique à 30 millions de vues par jour représente 413 Go, pour 8 Go de mémoire sur ma machine. | Tout doit tenir en mémoire, sur une machine : l'historique de navigation ne tient pas, et si la machine tombe, tout est perdu. Le cache sert en plus une valeur périmée tant que la copie n'a pas expiré. | Cassandra écrit sur disque, répartit les données sur plusieurs nœuds et les copie : le volume grandit en ajoutant des machines, et la panne d'un nœud ne bloque rien. |
| 4 | Cassandra | Écriture de 100 000 pages vues : 7979 par seconde, copiées sur 3 nœuds. Les 20 dernières pages d'un client : 0,861 ms (une seule partition). La requête par équipement est refusée ; avec `ALLOW FILTERING` elle lit toute la table : 39,204 ms. Panne d'un nœud (2/3 en service) : ONE répond en 0,969 ms, QUORUM en 1,353 ms, ALL échoue (NoHostAvailable). | Une table est conçue pour une requête : une question qui ne suit pas la clé est refusée, et il n'y a aucune jointure. « Les clients qui ont loué cet équipement ont aussi loué » demande de suivre client → équipement → client → équipement, ce qu'aucune table ne sert sans en dupliquer d'autres à la main. | Dans un graphe, suivre un lien ne coûte rien de plus : une recommandation à deux ou trois sauts reste rapide, sans créer une table par question. |
| 5 | Neo4j | Recommandation à partir de l'équipement 1 : à 2 sauts, 3,704 ms en Cypher contre 28,81 ms en SQL ; à 3 sauts, 22,287 ms contre 915,942 ms. Recherche « ponceuse pour la terrasse » par le nom : 50 équipements contiennent « ponceuse », dont 21 seulement servent à la terrasse, et 337 équipements pour la terrasse (des nettoyeurs haute pression) ne contiennent pas le mot et restent introuvables. | Le graphe ne trouve que ce qui est relié ou nommé : il recommande bien à partir des locations passées, mais il ne trouve pas un équipement qui ne porte pas le mot cherché et n'est relié à rien de ce que le client a loué. L'écart avec SQL se creuse avec les sauts : ×7,8 à 2 sauts, ×41 à 3 sauts, car chaque saut de plus coûte une jointure sur toute la table en SQL, alors que Cypher part des seuls nœuds atteints. | Chaque fiche devient un vecteur de sens : chercher, c'est trouver les vecteurs les plus proches, même sans mot commun. |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

## Vos expériences

**Étape 1 · recherche EAV avec 1 à 4 critères.** J'ai mesuré la même recherche de perceuses (type, sans fil, tension d'au moins 18 V, percussion, moins de 30 € par jour) en ajoutant un critère, donc une jointure, à chaque fois. Médianes : 3,278 ms (1 critère), 2,469 ms (2), 3,413 ms (3), 1,723 ms (4) ; les résultats passent de 1019 à 120. Le temps ne croît pas avec le nombre de critères : avec l'index sur (attribut, valeur), PostgreSQL absorbe ces jointures en quelques millisecondes, et un critère de plus réduit le nombre de lignes à traiter. Le coût de l'EAV n'est donc pas la durée mesurée mais la complexité : une jointure à écrire par critère, et des valeurs stockées en texte qu'il faut convertir. Cela confirme que la limite est le modèle, pas la vitesse.

**Étape 2 · de 1 à 32 clients simultanés.** J'ai relancé la lecture de fiches populaires avec 1, 2, 4, 8, 16 puis 32 clients, chacun dans son propre processus. Le p95 passe de 0,514 ms (1 client) à 0,556 ms (4), 0,713 ms (8), 1,098 ms (16) et 2,091 ms (32). Il double donc entre 8 et 16 clients : à 16 clients, il vaut 1,098 ms, au-dessus du double de 0,514 ms. Le débit monte de 2810 à 26 520 lectures par seconde, mais avec 32 fois plus de clients il n'est multiplié que par 9,4, et il ne gagne que 20 % entre 16 et 32 clients (22 109 contre 26 520) : c'est un palier. Ce qui sature, c'est probablement le processeur de ma machine, partagé entre les processus clients et le serveur MongoDB. Chaque lecture refait le même travail (réseau, serveur, index, lecture du document) pour une fiche qui n'a pas changé, ce qui justifie un cache en mémoire.

**Étape 3 · durée du cache de 2, 5, 10 puis 30 s.** J'ai baissé le tarif d'un équipement dans MongoDB et mesuré combien de temps `fiche()` continuait à renvoyer l'ancien : 2,0 s, 5,0 s, 10,1 s et 30,2 s pour des caches de 2, 5, 10 et 30 s. Le tarif reste donc périmé pendant toute la durée de vie de la copie, à quelques dixièmes de seconde près. Le compromis est direct : un cache court limite l'erreur sur le tarif mais renvoie les lectures vers MongoDB (toutes les 2 s, les cent fiches populaires y retournent), alors qu'un cache long soulage MongoDB mais affiche un tarif ancien jusqu'à 30 s. Pour LocaPro, je choisirais 5 s pour les tarifs : un tarif change rarement, mais l'écart avec le prix facturé est gênant pour le client.

**Étape 4 · une seconde table pour « qui a consulté l'équipement 7 ».** J'ai créé `consultations_par_equipement`, partitionnée par équipement, et je l'ai remplie avec les mêmes 100 000 événements : 7558 écritures par seconde. La requête passe à 1,236 ms (1 ligne), contre 39,204 ms avec `ALLOW FILTERING` sur la première table, soit environ 32 fois plus vite : on lit une seule partition au lieu de toute la table. Le prix est double. Chaque événement doit être écrit deux fois, une dans chaque table, ce qui double le travail d'écriture et rend l'application responsable de garder les deux tables d'accord ; et les données sont stockées en deux exemplaires, puis copiées sur trois nœuds. Cassandra pousse donc à dupliquer les données pour chaque requête, au lieu de joindre.

**Étape 5 · Cypher contre SQL pour un équipement très loué et un équipement peu loué.** J'ai comparé l'équipement 18180, le plus loué (27 clients), et l'équipement 4, peu loué (1 client). À 2 sauts, Cypher met 5,262 ms contre 27,568 ms en SQL pour le très loué (×5,2), et 2,122 ms contre 26,69 ms pour le peu loué (×12,6). À 3 sauts, Cypher met 93,866 ms contre 3698,88 ms en SQL pour le très loué (×39), et 7,972 ms contre 513,352 ms pour le peu loué (×64). L'écart dépend donc de la popularité, mais pas dans le sens où le graphe s'écroulerait quand l'équipement est populaire : Cypher reste plus rapide dans les quatre cas. Son temps suit le nombre de liens à parcourir (×2,5 à 2 sauts et ×11,8 à 3 sauts entre l'équipement peu loué et le très loué), puisqu'il part des seuls nœuds atteints. Le SQL, lui, paie à chaque saut une jointure de la vue sur elle-même, même quand l'équipement de départ est peu loué (environ 27 ms à 2 sauts dans les deux cas), et son coût explose à 3 sauts quand les clients sont nombreux (3,7 s). Le rapport est plus grand pour l'équipement peu loué parce que Cypher n'a presque rien à parcourir, alors que le SQL garde un coût de base élevé.

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : intel core i7-14650HX, 16 Go RAM, Windows, Docker ≈ 7.6 Go, 50 clients simultanés (étape 1), VSCode, Opéra, explorateur de fichiers, CLion, Pycharm, Zoom, Discord, Whatsapp ouverts. Puis WSL.

## Questions de l'étape 4

- **Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?** Ceux qui vérifient R + W > 3 : (1, 3), (2, 2), (2, 3), (3, 1), (3, 2) et (3, 3). Une lecture et une écriture partagent alors forcément au moins un nœud, qui porte la dernière valeur. Le plus courant est (2, 2) : QUORUM en lecture et en écriture.
- **Pourquoi QUORUM survit-il à la panne d'un nœud, et pas ALL ?** Avec trois copies, QUORUM attend 2 réponses : quand un nœud tombe, il en reste 2 et la lecture aboutit (1,353 ms dans ma mesure). ALL exige les 3 copies : avec un nœud arrêté, il ne peut plus être satisfait, et la lecture échoue (NoHostAvailable dans ma mesure). ONE répond aussi, mais il ne garantit pas de relire la dernière écriture.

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
