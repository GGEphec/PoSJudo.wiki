# Base de données

## Schéma relationnel
![SchemaBDDPoS](https://github.com/GGEphec/PoSJudo/blob/main/Documents/Base%20de%20donn%C3%A9es/Sch%C3%A9ma%20V1.PNG)


## Explications
### Table _commandes_
Cette table contiendra toutes les commandes qui seront passées pendant l'événement.<br>
- _idCommande_ : l'id de la commande, qui permettra que chaque commande passée soit unique
- _heureCommande_ : le timestamp à laquelle la commande est validée, qui sera utile pour les statistiques et les rapports

### Table _contenucommande_
Cette table 