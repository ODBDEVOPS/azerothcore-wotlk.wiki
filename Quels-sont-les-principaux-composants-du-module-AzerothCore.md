![image](https://github.com/user-attachments/assets/0ae324ec-3a45-419b-9380-62e5f5703625)
# Structure de fichiers
* Un dossier principal pour le module, situé dans le répertoire modules/ d'AzerothCore[1](https://www.azerothcore.org/wiki/directory-structure).
* Un fichier source C++ (.cpp) pour gérer le chargement du script[4](https://www.azerothcore.org/wiki/create-a-module).
* Des fichiers de script contenant la logique du module.
* Un fichier de configuration (.conf.dist) si le module nécessite des paramètres configurables[2](https://www.azerothcore.org/wiki/the-modular-structure).
# Éléments fonctionnels
* Script Hooks : Fonctions implémentées dans le core permettant au module d'interagir avec le serveur dès son initialisation[2](https://www.azerothcore.org/wiki/the-modular-structure).
* CMake Hooks : Permettent d'exécuter des opérations pendant la phase de compilation d'AzerothCore, comme l'installation de fichiers de configuration personnalisés[2](https://www.azerothcore.org/wiki/the-modular-structure).
* Bash Hooks : Permettent au module d'interagir avec le tableau de bord bash d'AzerothCore, par exemple pour exécuter automatiquement du code SQL lors de l'installation ou de la désinstallation du module[2](https://www.azerothcore.org/wiki/the-modular-structure).
# Fichiers supplémentaires
* Un fichier README détaillant l'installation et l'utilisation du module[5](https://www.azerothcore.org/wiki/installing-a-module).
* Des fichiers SQL pour les modifications de base de données nécessaires[5](https://www.azerothcore.org/wiki/installing-a-module).
* Un fichier include.sh dans le répertoire racine pour interagir avec le système bash d'AzerothCore[2](https://www.azerothcore.org/wiki/the-modular-structure).
# Intégration
* Les modules utilisent la structure modulaire d'AzerothCore pour étendre les fonctionnalités du jeu sans modifier directement le core, ce qui facilite la maintenance et les mises à jour[2](https://www.azerothcore.org/wiki/the-modular-structure).













