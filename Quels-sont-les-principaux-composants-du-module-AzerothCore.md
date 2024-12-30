![image](https://github.com/user-attachments/assets/0ae324ec-3a45-419b-9380-62e5f5703625)
# Structure de fichiers
* Un dossier principal pour le module, situé dans le répertoire modules/ d'AzerothCore [1](https://www.azerothcore.org/wiki/directory-structure).
* Un fichier source C++ (.cpp) pour gérer le chargement du script[4](https://www.azerothcore.org/wiki/create-a-module).
* Des fichiers de script contenant la logique du module.
* Un fichier de configuration (.conf.dist) si le module nécessite des paramètres configurables [2](https://www.azerothcore.org/wiki/the-modular-structure).
# Éléments fonctionnels
* Script Hooks : Fonctions implémentées dans le core permettant au module d'interagir avec le serveur dès son initialisation [2](https://www.azerothcore.org/wiki/the-modular-structure).
* CMake Hooks : Permettent d'exécuter des opérations pendant la phase de compilation d'AzerothCore, comme l'installation de fichiers de configuration personnalisés[2](https://www.azerothcore.org/wiki/the-modular-structure).
* Bash Hooks : Permettent au module d'interagir avec le tableau de bord bash d'AzerothCore, par exemple pour exécuter automatiquement du code SQL lors de l'installation ou de la désinstallation du module[2](https://www.azerothcore.org/wiki/the-modular-structure).
# Fichiers supplémentaires
* Un fichier README détaillant l'installation et l'utilisation du module[5](https://www.azerothcore.org/wiki/installing-a-module).
* Des fichiers SQL pour les modifications de base de données nécessaires[5](https://www.azerothcore.org/wiki/installing-a-module).
* Un fichier include.sh dans le répertoire racine pour interagir avec le système bash d'AzerothCore[2](https://www.azerothcore.org/wiki/the-modular-structure).
# Intégration
* Les modules utilisent la structure modulaire d'AzerothCore pour étendre les fonctionnalités du jeu sans modifier directement le core, ce qui facilite la maintenance et les mises à jour[2](https://www.azerothcore.org/wiki/the-modular-structure).

# Quels types de modules peuvent être ajoutés à AzerothCore
AzerothCore permet d'ajouter plusieurs types de modules pour étendre les fonctionnalités du jeu sans modifier directement le cœur du serveur. Les principaux types de modules pouvant être ajoutés sont :
1. 1. Modules de scripts : Ces modules utilisent les "script hooks" pour ajouter ou modifier des fonctionnalités du jeu. Ils peuvent interagir avec le serveur dès son initialisation[1](https://www.azerothcore.org/wiki/the-modular-structure).
1. 1. Modules de configuration : Ils permettent d'ajouter des fichiers de configuration personnalisés (*.conf) qui seront chargés au démarrage du serveur[1](https://www.azerothcore.org/wiki/the-modular-structure).
1. 1. Modules d'interaction avec la base de données : Ces modules peuvent exécuter automatiquement du code SQL lors de l'installation ou de la désinstallation, par exemple pour ajouter ou supprimer des tables dans la base de données[1](https://www.azerothcore.org/wiki/the-modular-structure).
1. 1. Modules de collection : Comme "ALL THE THINGS", qui permet de suivre la progression des collections de joueurs (donjons, raids, montures, transmogrification, etc.)[2](https://wallgaming.com/guide-les-addons-indispensables-pour-wow-shadowlands/).
1. 1. Modules d'optimisation de gameplay : Par exemple, "Azeroth Auto Pilot" qui guide les joueurs pour monter en niveau rapidement[2](https://wallgaming.com/guide-les-addons-indispensables-pour-wow-shadowlands/).
1. 1. Modules de gestion de personnages : Tels que "Altoholic-Retail" qui offre une vue d'ensemble sur tous les personnages d'un compte[2](https://wallgaming.com/guide-les-addons-indispensables-pour-wow-shadowlands/).
1. 1. Modules d'interface utilisateur : Comme "Bagnon" qui améliore la gestion de l'inventaire[2](https://wallgaming.com/guide-les-addons-indispensables-pour-wow-shadowlands/).
1. 1. Modules de farming : "FarmIt" et "GatherMate2" sont des exemples qui facilitent la récolte de ressources[2](https://wallgaming.com/guide-les-addons-indispensables-pour-wow-shadowlands/).
Ces modules peuvent être développés en utilisant la structure modulaire d'AzerothCore, ce qui permet de maintenir un cœur propre et facile à mettre à jour[1](https://www.azerothcore.org/wiki/the-modular-structure)[3](https://www.azerothcore.org/wiki/create-a-module).












