# MongoDB Replication & Sharding – Airbnb Dataset

## Objectif du projet

Mettre en place une architecture MongoDB distribuée en utilisant :
- la réplication pour la haute disponibilité
- le sharding pour la distribution des données par localité

##  Technologies utilisées

- MongoDB Enterprise 4.4
- Mongo Shell
- MongoDB Database Tools (mongoimport)
- Studio 3T
- Windows

## Architecture mise en place

###  Réplication

Replica Set `rs0` :
- Primary : localhost:27017
- Secondary : localhost:27018
- Arbiter : localhost:27019

Objectif : assurer la haute disponibilité et la tolérance aux pannes.
-----
###  Sharding

Cluster MongoDB avec :
- mongos : port 27020
- Config servers : cfg1, cfg2, cfg3
- Shards :
  - shardParis (localhost:27021)
  - shardLyon (localhost:27022)

## Stratégie de distribution

- Clé de sharding : `city`
- Justification :
  - Les requêtes sont majoritairement locales
  - Optimisation des performances par ville
  - Scalabilité horizontale

## Données

- Paris : 95 885 annonces
- Lyon : 9 973 annonces
- Total : 105 858 documents

Les données sont distribuées automatiquement entre les shards selon la valeur du champ `city`.
------
## Résultats

- Données correctement réparties entre Paris et Lyon
- Requêtes locales optimisées
- Architecture prête pour un environnement de production

## Preuves

Voir le dossier `résultat/` :
- rs.status()
- getShardDistribution()

## Conclusion

Ce projet démontre l’efficacité de MongoDB pour gérer des bases de données distribuées à grande échelle en combinant réplication et sharding.
