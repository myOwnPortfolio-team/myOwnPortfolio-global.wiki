# Pré-requis
## Minimaliste:
- [Docker](https://docs.docker.com)
- [docker-compose]() _(préférable mais non obligatoire)_

## Optimal:
- [npm](https://docs.npmjs.com)
- [nodejs](https://nodejs.org/en/)
- [gulp](http://gulpjs.com)
- [sass](http://sass-lang.com)
- [json-sass](https://github.com/vigetlabs/sass-json-vars)
- [browserify](http://browserify.org) _(optionnel)_

__NOTE__: L'utilisation de docker n'est pas requise avec cette configuration

# Compilation
Un répertoire `dist` contenant l'ensemble des fichiers du site sera généré.

## Configuration minimaliste
### Avec Docker
- Création et lancement du container permettant la compilation:
```bash
$ docker run --name=compile_myownportfolio --volume=$(pwd):/root/project -it macbootglass/myownportfolio bash compile.sh
```

- Création et lancement du container permettant le lancement du serveur web sur le port 3000, et donc de visualiser l'affichage:
```bash
$ docker run --name=start_server_myownportfolio --volume=$(pwd):/root/project -it macbootglass/myownportfolio bash start_server.sh
```

### Avec docker-compose
- Création et lancement des deux containers ci-dessus:
```bash
$ docker-compose -f ./etc/docker-compose.yml up -d
```

### Dans les deux cas
- Vous pouvez relancer les containers par le biais de la commande:
```
$ docker start $container_name -d
```
(avec `$container_name` valant `compile_myownportfolio` ou `start_server_myownportfolio`).

#### Note
L'image [docker utilisée](https://hub.docker.com/r/macbootglass/myownportfolio/) est disponible [ici](./etc/Dockerfile) et peut être construite localement par le biais de la commande suivante:
```bash
$ docker build ./etc/Dockerfile/Dockerfile -t macbootglass/myownportfolio:latest
```

## Configuration optimale
```bash
$ npm install
$ gulp
```


# Déploiement
Plusieurs options sont maintenant possibles:
- déployer cette archive sur [github pages](https://pages.github.com)
- déployer cette archive sur un serveur web personnel
- lancer le site web en local (localhost:3000)