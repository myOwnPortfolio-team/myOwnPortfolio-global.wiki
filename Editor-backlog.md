# Version 3.0 (Camembert)
* Le serveur peut recevoir des requêtes utilisateur de compilation
* Le serveur compile un portfolio à partir de myownportfolio-core
* Le serveur héberge un serveur http, contenant les portfolios générés par les utilisateurs
* L'authentification via GitHub à partir du portfolio est fonctionnelle
* Il est possible de lancer une compilation depuis myownportfolio-editor

# Version 2.0 (Boursin)
* Présence d'une page d'accueil
* Présence d'une page de [rendu possible](https://gist.github.com/MacBootglass/b1dba4a3db99886dc1257ca64c1356d5) (affichage d'un [rendu préalablement généré](thibault.theologien.fr))
* Mise à jour du splash screen
* Affichage du splash screen uniquement durant le chargement de la liste des modules et des schémas json)
* Affichage du splash screen sur la version web
* Affichage des inputs permettant la création du portfolio à partir des [types définis](https://gist.github.com/MacBootglass/79671d5a0d50f661fb17abe7e5e12af6) dans les schémas json

# Version 1.0 (Abondance)
* Squelette de l'application: tous les éléments/blocs représentés dans la [maquette](https://www.figma.com/proto/Y7y5nLofqUgkcL47BdjzbShS/MyOwnPortfolioEditor?node-id=11%3A0&scaling=contain&redirected=1) sont présents (header, ...)
* [Affichage de la liste des modules](https://github.com/myOwnPortfolio-team/myOwnPortfolio-core/tree/master/app/modules): la liste des modules est affichée selon l'affichage représenté dans la maquette. 
* [Récupération de la liste des modules depuis l'API Rest de GitHub](https://gist.github.com/MacBootglass/5264b5408e5472100ab892e35c7bfa8a)
* [Récupération des schémas JSON depuis l'API Rest de GitHub](https://gist.github.com/MacBootglass/5264b5408e5472100ab892e35c7bfa8a)
* Sauvegarde des schémas JSON et de la liste des modules dans l'indexedDB