# Pré-requis
* [npm](https://docs.npmjs.com)
* [nodejs](https://nodejs.org/en/)
* [sass](http://sass-lang.com)

# Compilation

## Développement
Il est possible de compiler l'application en mode développement. Ce mode permet de voir en temps réel les modifications effectuées sur l'application mais
nécessite d'avoir un serveur **webpack** en cours d'exécution. Ce mode ne produit pas d'exécutable utilisable ultérieurement.

Les étapes à suivre pour le lancement de l'application dans ce mode sont les suivantes :

```sh
$ npm install
$ npm run-script watch
```

Dans un second terminal :

```sh
$ npm start
```