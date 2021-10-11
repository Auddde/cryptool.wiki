# Environnement de développement
![](https://user-images.githubusercontent.com/79091120/136742906-b9120171-e694-47c5-a294-92e31152e31f.jpg)

# Base de données MCD
Grâce à l’API coinmarketCap, nos équipes récupéreront les 50 cryptomonnaies les plus populaires pour cette version 1 de Cryptool.
![](https://user-images.githubusercontent.com/79091120/136742495-e24a2c06-9c6c-43b8-9061-4be78579fd8e.png)

# Choix techniques
## Front end
Aucun framework ne sera utilisé, puisque Cryptool aura sa propre grille css.
Le moteur Twig, dépendance de Symfony sera utilisé pour la gestion de l’affichage

## Back end
Le développement de l’application se fera sous PHP, via notamment le framework Symfony. 
Celui-ci propose plusieurs avantages : il est le garant -grâce à un cadre de travail plus ou moins imposé - d’une certaine homogénéité et de la mise en place de bonnes pratiques. 
Les nombreuses bibliothèques qu’il propose permettent de gagner du temps.

## API Externe
CoinMarketCap API sera utilisé pour récupérer les informations sur les cryptomonnaies, notamment en ce qui concerne la valeur du cours.
Il faudra veiller à limiter au maximum les appels à l’API et économiser les crédits !

Plusieurs endpoints sont possibles pour récupérer les valeurs nécessaires (soit le cour pour les cryptomonnaies concernées)

* [https://coinmarketcap.com/api/documentation/v1/#operation/getV1CryptocurrencyListingsLatest ](https://coinmarketcap.com/api/documentation/v1/#operation/getV1CryptocurrencyListingsLatest ). Permet de récupérer un grand nombre d’information pour toutes les cryptomonnaies.Point négatif : Il y a 12 000 cryptomonaies et 1 crédit supplémentaire tous les 200 résultats. Il est possible de ne sélectionner que les 50 premières cryptomonnaies, mais le rang changent régulièrement : cela n’est donc pas viable.

* [https://coinmarketcap.com/api/documentation/v1/#tag/tools endpoint](https://coinmarketcap.com/api/documentation/v1/#tag/tools endpoint) : /v1/tools/price-conversion. Permet de récupérer pour une cryptomonnaie son cours. Utilise un crédit. Il conviendra, pour les pages listant les transactions, de générer un tableau unique des crypto utilisées afin de ne pas faire des appels inutiles. Cette solution est à privilégiée pour cette version 1. A noter que le choix du endpoint utilisé pourra être amené à évoluer en fonction des besoins

# Fonctionnalités / Prévisions des tests

## Connexion
** En tant qu'utilisateur, je veux me connecter à Cryptool pour avoir accès à mes données. **
Cryptool doit avoir un système d’authentification permettant à l’utilisateur connecté d’atteindre ses informations et 
de pouvoir interagir dessus.
Contraintes :
Il ne doit pas être possible :
*  d’accéder aux pages dédiées aux comptes sans être connecté
*  d’accéder aux informations d’un autre utilisateur.

## Deconnexion
** En tant qu’utilisateur, je veux me déconnecter à Cryptool pour fermer l’accès à mes données **
Cryptool doit avoir un système de déconnexion permettant à l’utilisateur de quitter son compte.
Contraintes :
Il ne doit pas être possible :
* d’accéder aux pages dédiées à mon compte une fois déconnecté, via un retour en arrière par exemple.

## Afficher un item
** En tant qu’utilisateur, je veux afficher un item (transaction / portefeuille )pour lire les informations liées**
Cryptool affichent à l’écran les items tels que le portefeuille ou une transaction.Il s’agit de données sensibles car financières. Il est conseiller d’utiliser dans les URL les ** UUID **plutôt que les ID trop prévisibles.
Contraintes : Il ne doit pas être possible :
* d’accéder à un item n’appartenant pas à l’utilisateur

## Calcul du solde total
* *En tant qu’utilisateur, je veux connaitre mon solde total (original ou selon le cours), pour pouvoir me projeter financièrement **
Pour chaque utilisateur connecté, Cryptool doit calculer le solde total en additionnant toutes les transactions effectuées par l’utilisateur concerné.
Contraintes :L’affiche de la somme doit être sous le format suivant : xx xxx,xx€

## Calculer de la valorisation en %
**En tant qu’utilisateur, je veux connaitre la valorisation de ma transaction pour juger de sa rentabilité**
Cryptool doit pouvoir calculer la valorisation en % d’une transaction en fonction de sa valeur initiale et de sa valeur du jour

## Calculer le gain ou la perte selon le cours
**En tant qu’utilisateur, je veux connaitre la valeur actuelle de ma transaction selon le cours, pour comparer avec le prix intial**
Cryptool doit pouvoir récupérer via l’API CoinmarketCap le cours du jour de chaque devise et ainsi calculer le gain ou la perte sur l’actif.
Limiter les appels à l’API s’avère indispensable. Il convient alors de récupérer la valeur du cours pour toutes les cryptomonnaies via 
le endpoint /v1/tools/price-conversion pour une page transaction (plus léger). 
Contraintes : Il ne doit pas être possible pour un utilisateur de rafraichir la page à l’infini afin de générer un nombre importants d’appels vers l’API

## Générer un graph symfony UX sur 7 jours
** En tant qu’utilisateur, je veux visualiser la progression de mes soldes sur une semaine pour juger de la rentabilité **
Cryptool doit générer pour chaque utilisateur un graphique de type courbe, permettant de comparant le solde initial au solde selon le cours pour les 6 derniers jours + aujourd’hui.
Technique : 
* Utilisation de symfonyUX et chart.js
*  Pour chaque utilisateur, Cryptool enregistrera en base de données le solde total et le solde selon le cours pour les 7 derniers jours. La mise en place d’une tâche CRON s’avère nécéssaire
Contraintes : Aucun graph ne doit être généré si 
l’utilisateur n’a aucune entrée en base de 
données

## Ajouter un portefeuille
** En tant qu’utilisateur, je veux ajouter un portefeuille pour me souvenir des informations qui lui sont liées **
Un formulaire doit permettre à l’utilisateur d’ajouter le portefeuille de son choix. Ce formulaire contient les champs liées à la classe, dont certains sont optionnels.
Contraintes :
Il ne doit pas être possible :
* de lier un portefeuille à un type qui n’existe pas
* de rentrer des informations invalides pour chacun des champs (vide ou format non attendu)
* d’écrire du code HTML, ou s’insérer des scripts
* d’ajouter un portefeuille lié à un autre utilisateur

## Editer un portefeuille
** En tant qu’utilisateur, je veux éditer un portefeuille pour afficher des informations à jour **
Un formulaire d’édition permet à l’utilisateur de modifier les valeurs de son portefeuille
Contraintes :
Il ne doit pas être possible :
* De modifier le formulaire d’un autre utilisateur en modifier l’UIID dans l’url
* de rentrer des informations invalides pour chacun des champs (vide ou format non attendu)
* d’écrire du code HTML, ou s’insérer des scripts

## Supprimer un portefeuille
** En tant qu’utilisateur, je veux supprimer un portefeuille pour n’afficher que des portefeuilles valides **
Cryptool permet à l’utilisateur de supprimer un portefeuille. La suppression du portefeuille n’entraine pas la suppression des transactions qui lui sont liées. Mais met à jour celles-ci.
Il est déconseillé de passer dans l’url l’id des items à supprimer (**privilégier POST à **
**la place de GET**) afin de récupérer l’item à supprimer.
Il est conseiller d’afficher une modale permettant de valider le choix de suppression.
Contraintes ::Il ne doit pas être possible de supprimer un item qui ne nous appartient pas.

## Ajouter une transaction
** En tant qu’utilisateur, je veux ajouter une transaction pour mettre mon solde à jour **
Un formulaire doit permettre à l’utilisateur d’ajouter la transaction de son choix. Ce formulaire contient les champs liées à la classe, dont certains sont optionnels.
Contraintes :
Il ne doit pas être possible :
* de lier la transaction au portefeuille d’un autre user.
* de rentrer des informations invalides pour chacun des champs (vide ou format non attendu)
* de choisir une cryptomonnaies qui n’existe pas

## Editer une transaction
** En tant qu’utilisateur, je veux éditer une transaction pour afficher des informations à jour **
Un formulaire d’édition permet à l’utilisateur de modifier les valeurs de sa transaction
Contraintes :
Il ne doit pas être possible :
* De modifier le formulaire d’un autre utilisateur en modifiant l’UIID dans l’url
* de rentrer des informations invalides pour chacun des champs (vide ou format non attendu)
* d’écrire du code HTML, ou s’insérer des scripts

## Supprimer une transaction
** En tant qu’utilisateur, je veux supprimer un portefeuille pour n’afficher que des portefeuilles valides **
Cryptool permet à l’utilisateur de supprimer une transaction.
Il est déconseillé de passer dans l’url l’id des items à supprimer (**privilégier POST à la place de GET)** afin de récupérer l’item à 
supprimer.
Il est conseiller d’afficher une modale permettant de valider le choix de suppression.
Contraintes : Il ne doit pas être possible de supprimer un item qui ne nous appartient pas.