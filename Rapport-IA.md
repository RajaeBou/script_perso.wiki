# Outil Utilisé : ChatGPT
ChatGPT a été l’unique outil utilisé pour le développement de ce projet. Il a joué un rôle essentiel dans toutes les étapes du processus, notamment la conception, l’implémentation des fonctionnalités, et la résolution des problèmes techniques. Grâce à cet outil, le projet a progressé rapidement, avec des solutions précises et des conseils qui ont significativement amélioré la structure et la qualité du programme.

# Utilisation de ChatGPT

1. Conception et Structuration
ChatGPT a fourni des conseils pour structurer le projet en plusieurs modules (par exemple, data_processing, database_manager, search, etc.), ce qui a facilité l’organisation et la modularité du code.

Par exemple, la séparation des responsabilités entre la consolidation des données et leur insertion dans la base de données a été suggérée pour respecter les bonnes pratiques.

2. Résolution de Problèmes
Lors de problèmes techniques, ChatGPT a servi de guide :

Gestion des doublons : ChatGPT a proposé d'utiliser groupby() et agg() de la bibliothèque Pandas pour additionner les quantités lors de la consolidation des données provenant de plusieurs fichiers CSV.
Création des requêtes SQL : ChatGPT a généré des requêtes SQL claires pour la gestion de la base SQLite, comme la création de la table stocks et l'insertion des données consolidées.

3. Ajout de Fonctionnalités Clés
ChatGPT a suggéré et aidé à implémenter des fonctionnalités utiles, comme :

Affichage des stocks : Une commande --afficher a été ajoutée pour lister tous les stocks existants dans la base.
Recherche avancée : La recherche par critères (categorie, prix_max) a été optimisée pour afficher des résultats lisibles ou un message clair si aucun produit ne correspond.
Consolidation avec addition des quantités : La gestion des doublons a été intégrée, permettant de combiner les produits identiques avec une addition automatique des quantités.

## Expérience avec ChatGPT
Ce qui a bien fonctionné :
Explications détaillées :
ChatGPT a fourni des solutions précises tout en expliquant clairement des concepts complexes comme :

Le fonctionnement des agrégations avec Pandas (groupby, agg).
La gestion des transactions dans SQLite pour éviter les doublons.
Gain de temps :
ChatGPT a permis de résoudre rapidement des problèmes tels que la consolidation de données, la génération de rapports CSV, ou la création d'une structure SQL robuste.

Proposition d'idées pertinentes :
L'outil a proposé des fonctionnalités pratiques comme :

L’export des résultats de recherche.
La gestion des messages d’erreur explicites.
Ce qui a moins bien fonctionné :
Précision des demandes :
Les réponses de ChatGPT dépendaient fortement de la clarté des questions posées. Par exemple, une question vague sur la gestion des doublons a nécessité plusieurs reformulations pour obtenir une solution optimale.

Approche générique au départ :
Certaines propositions initiales manquaient de contexte (par exemple, générer du code pour une base PostgreSQL alors que SQLite était utilisé). Cela demandait un ajustement manuel.