## Consolidation des fichiers CSV
* SMART :
* Spécifique : Consolide plusieurs fichiers sources en un fichier Excel unique.
* Mesurable : Additionne les quantités pour les produits identiques (doublons).
* Atteignable : Utilise Pandas pour la manipulation et openpyxl pour la sauvegarde.
* Réaliste : Gestion automatique des doublons et export des données consolidées.
* Temporel : Traitement instantané en quelques secondes.


## Recherche de produits avec filtres
* SMART :
* Spécifique : Filtrage des stocks par catégorie et prix unitaire.
* Mesurable : Retourne un nombre précis de résultats.
* Atteignable : Utilise des requêtes SQL dynamiques pour la recherche.
* Réaliste : Compatible avec des critères multiples.
* Temporel : Temps de réponse instantané.


## Affichage du contenu complet des stocks
* SMART :
* Spécifique : Visualisation complète des stocks existants.
* Mesurable : Retourne toutes les lignes présentes dans la table.
* Atteignable : Fonction simple et accessible.
* Réaliste : Utile pour les vérifications manuelles.
* Temporel : Affichage rapide des données.

## Génération d’un rapport des stocks
SMART :
Spécifique : Produit un fichier CSV de synthèse basé sur la catégorie.
Mesurable : Organise et additionne les quantités par catégorie.
Atteignable : Utilise Pandas pour la génération de rapport.
Réaliste : Génère un fichier rapport_stock.csv.
Temporel : Instantané pour les volumes de données raisonnables.

## _Résumé des Fonctionnalités_
* Consolidation des fichiers CSV (gestion des doublons et quantités).
* Insertion dans la base de données SQLite avec traitement des doublons.
* Recherche des stocks selon des critères (catégorie, prix).
* Affichage complet des stocks présents dans la base de données.
* Génération d’un rapport CSV par catégorie.

