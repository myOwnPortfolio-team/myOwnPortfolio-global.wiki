[![Codacy Badge](https://api.codacy.com/project/badge/Grade/d0ce439dd8404795bbed5e48f84b6185)](https://www.codacy.com/app/MacBootglass/myOwnPortfolio-core?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=myOwnPortfolio-team/myOwnPortfolio-core&amp;utm_campaign=Badge_Grade)

# Description du projet
Permet la création et le déploiement rapide d'un portfolio personnalisé et multilingue.

Cliquez __[ici](https://macbootglass.github.io)__ afin de visualiser un exemple de rendu possible.

Une présentation Reveal.js du projet est disponible __[ici](http://macbootglass-presentations.azurewebsites.net/presentations/myOwnPortfolio/#/)__.

# Fonctionnement
Le répertoire [app/config](https://github.com/myOwnPortfolio-team/myOwnPortfolio-global/app/config) contient l'ensemble de la configuration des modules du site, et donc du site en lui même.

C'est dans le fichier [app/config/modules_list.json](https://github.com/myOwnPortfolio-team/myOwnPortfolio-global/app/config/modules_list.json) que sont spécifiés tous les modules utilisés, ainsi que les liens vers leurs fichiers de configuration.

Il est important de noter que tous les fichiers JSON utilisés doivent répondre à un schéma JSON prédéfini (utilisation des normes [suivantes](http://json-schema.org/examples.html)). Vous pouvez en consulter la liste [ici](https://myownportfolio-team.github.io/myOwnPortfolio-core/docs/json_schema/index.html).