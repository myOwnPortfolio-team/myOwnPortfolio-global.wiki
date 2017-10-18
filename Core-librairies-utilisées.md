# Librairies utilisées

## [Timelined](https://github.com/andriussev/timelined)
Permet l'affichage d'une timeline. Est utilisé dans le module [rubric](./app/modules/rubric).

## [ajv](https://github.com/epoberezkin/ajv)
Permet la validation des schémas JSON. Est utilisé par le script de génération [generate_modules_list.js](./etc/scripts/generate_modules_list.js).

## [aos](https://github.com/michalsnik/aos)
Permet l'ajout d'animations de l'apparition à l'écran de balises HTML déterminées. Pour plus de détails cliquez [ici](https://michalsnik.github.io/aos/).

## [bootstrap](https://github.com/twbs/bootstrap)
Permet l'ajout de styles CSS préconfigurés. Pour plus de détails cliquez [ici](https://v4-alpha.getbootstrap.com).

## [docson](https://github.com/lbovet/docson)
Permet la génération de la documentation pour les schémas JSON.

## [express](https://github.com/expressjs/express)
Permet le lancement d'un serveur web minimaliste sur la machine hôte.

## [font-awesome](https://github.com/FortAwesome/Font-Awesome)
Permet l'ajout de nombreux icônes. Est notamment utilisé dans le module [navbar](./app/modules/navbar) lors de l'affichage mobile. Pour plus de détails sur son utilisation cliquez [ici](http://fontawesome.io).

## [headroom.js](https://github.com/WickyNilliams/headroom.js)
Permet de gérer l'apparition (affichage) du module [navbar](./app/modules/navbar) en fonction de l'utilisation de la barre de scroll sur le site généré.

## [particlesjs](https://github.com/marcbruederlin/particles.js)
Permet l'affichage d'un fond animé. Est utilisé dans le module [home](./app/modules/home)

## [rc-progress](https://github.com/fis-components/rc-progress)
Permet l'affichage de barres de progression dynamiques. Est utilisé dans le module [skill_list](./app/modules/skill_list).

## [react-d3-map](https://github.com/react-d3/react-d3-map)
Permet l'affichage d'une carte du monde. Est utilisé dans le module [map](./app/modules/map).

## [react-helmet](https://github.com/nfl/react-helmet)
Permet de modifier le contenu du block `<head>`.
Ainsi, il est possible de modifier la balise `<title>` (nom dans l'onglet) ou encore le favicon à partir du fichier de configuration [app_properties](./app/config/app_properties.json).

## [react-markdown](https://github.com/rexxars/react-markdown)
Permet le rendu de contenu textuel au format markdown. Est utilisé dans les modules [rubric](./app/modules/rubric) et [footer](./app/modules/footer).

## [react-on-visible](https://github.com/dazld/react-on-visible)
Permet de lancer des événements selon le pourcentage déterminé de l'affichage d'un élément sur l'écran de l'utilisateur. Est utilisé dans le module [skill_list](./app/modules/skill_list) afin de lancer l'animation de chargement des barres de progression.

## [react-rotating-text](https://github.com/adrianmcli/react-rotating-text)
Permet le rendu de textes déterminés "comme s'ils étaient saisis en direct". Est utilisé dans le module [home](./app/modules/home)

## [slug](https://github.com/dodo/node-slug)
Permet de transformer des chaînes de caractères selon la norme RFC 3986.
Cette librairie est utilisée pour la génération des ids des modules à partir du nom indiqué dans le fichier [modules_list.json](./app/config/modules_list.json) ainsi que pour les attributs keys parfois requis par ReactJS.