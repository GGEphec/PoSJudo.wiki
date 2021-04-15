# Base de données

## Schéma relationnel
![SchemaBDDPoS](https://github.com/GGEphec/PoSJudo/blob/main/Documents/Base%20de%20donn%C3%A9es/Sch%C3%A9ma%20V1.PNG)


## Explications

La base de données est divisée en deux parties.
- Dans la première, on peut retrouver tout ce qui concerne les commandes des clients.
- Dans la seconde, on peut retrouver tout ce qui concerne les mises en sécurité de l'argent.


## Partie commande

#### La table Commandes
Cette table va contenir toutes les commandes passées lors de l'événement. Dans cette table, on retrouve : 
- L'_idCommande_ qui permet d'identifier de manière unique chaque commane passée.
- L'_heureCommande_ qui permet de savoir quand la commande a été passée.

### La table Produits
Cette table va contenir tout les produits qui sont disponlible à l'achat lors de l'événement. Cette table va équalement enregistrer la position du produit sur l'écran ainsi que la couleur de fond de la touche. Dans cette table, on retrouve : 
- L'_idProduit_ qui permet d'identifier le produit de manière unique ainsi que de savoir sa position sur l'écran.
- Le _prixUnitaireProduit_ qui permet de savoir quelle est le prix du produit.
- La _descriptionProduit_ qui permet de savoir quel produit est vendu.
- La _couleurRProduit_ qui permet d'enregistrer la composante R du code couleur du produit.
- La _couleurGProduit_ qui permet d'enregistrer la composante G du code couleur du produit.
- La _couleurBProduit_ qui permet d'enregistrer la composante B du code couleur du produit.



### La table Contenu commande
Cette table va permettre de faire le lien entre les commandes et les produits. Dans cette table, on retrouve : 
- L'_idCommande_ qui permet de savoir à quelle commande on fait référence.
- L'_idProduit_ qui permet de savoir à quel produit on fait référence.
- Le _nombreProduit_ pour savoir combien de fois le produit a été commandé dans la commande.


## Partie argent

### La table Sorties


### La table Argent


### La table Contenu sortie
=======
### Table _commandes_
Cette table contiendra toutes les commandes qui seront passées pendant l'événement.<br>
- _idCommande_ : l'id de la commande, qui permettra que chaque commande passée soit unique
- _heureCommande_ : le timestamp à laquelle la commande est validée, qui sera utile pour les statistiques et les rapports

### Table _contenucommande_
Cette table 

