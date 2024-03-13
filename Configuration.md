# Configuration de l'environnement

## Démarrage du LLM

our faire fonctionner le LLM de l'extension, nous avons besoin d'être capable d'exécuter des conteneurs Docker. Vous pouvez utilisé Docker desktop : https://www.docker.com/products/docker-desktop/ .

Vous devez build l'image avec la commande : 

```
docker build -t llm-bot --file Dockerfile .
```

Ensuite, vous devez exécuter votre image dans un conteneur. Vous pouvez le faire avec la commande :

```
docker run --gpus all -p 80:80 test llm-bot
```

Lorsque le conteneur est en exécution, il faut lancer le chargement du LLM avec la requête HTTP ```127.0.0.1/premierdem```.
Le LLM est opérationnel et peut recevoir les requêtes de l'extension. 

## Utilisation de l'extension Chrome

Il est possible de télécharger l'extension Chrome directement sur le Chrome Web Store ou de l'importer manuellement dans les extensions du fureteur Chrome en activant le mode développeur.

Par défaut, l'extension est activée et est utilisable sur les pages de Pull Request de GitHub. Les paramètres peuvent être modifiés dans l'onglet `Settings`.

L'extension nécessite un Personnal Access Token (GitHub) pour lire les répertoires GitHub et transmettre l'information nécessaire au LLM. 

Pour faire fonctionner l'extension, il suffit de fournir un Personnal Access Token et d'écrire un commentaire dans le champ désigné pour la Pull Request en question.

Il faut ensuite appuyer sur l'icone du Bot dans la boîte de commentaire pour activer la requête au LLM, Le LLM enverra alors une réponse dans une boîte connexe à la boîte de commentaire.

## Utilisation du GPU

Nous avons testé l'utilisation du LLM sur le CPU et sur le GPU d'un des ordinateurs de développement.

Les composants utilisés sont les suivants:
- CPU: AMD Ryzen 5 3600X 6-Core, 12-Thread
- GPU: Nvidia 3060 TI 8 Gb

| Type de Traitement | Temps (minutes) | % de Performance Supplémentaire |
|---------------------|-----------------|---------------------------------|
| CPU                 |       10        |               -                 |
| GPU (sans CUDA)     |        4        |            60.0%               |
| GPU + CUDA          |        2        |            80.0%               |

On remarque que l'utilisation du GPU et de CUDA Tools est critique à l'obtention d'un temps de réponse raisonnable.

## Outils

### Docker

Docker est une plateforme de virtualisation légère permettant de créer, distribuer et exécuter des applications dans des conteneurs logiciels.

Dans le projet, Docker est utilisé pour créer une image contenant l'environnement Python nécessaire pour exécuter l'application, en installant les dépendances et en configurant le service. Cette image est ensuite utilisée pour créer des conteneurs dans lesquels l'application est exécutée de manière isolée et portable sur n'importe quel système compatible Docker.

### CUDA Tools

CUDA (Compute Unified Device Architecture) est une plateforme de calcul parallèle développée par NVIDIA. Elle permet d'utiliser la puissance de calcul des GPU NVIDIA pour accélérer les calculs parallèles dans divers domaines tels que l'apprentissage profond, la simulation physique, la science des données, etc.

Pour installer CUDA Toolkit, suivez ces étapes :

1. Rendez-vous sur le site officiel de NVIDIA et téléchargez la version appropriée du CUDA Toolkit en fonction de votre système d'exploitation et de votre GPU.
2. Suivez les instructions d'installation fournies dans la documentation de CUDA Toolkit pour votre système d'exploitation.
3. Une fois l'installation terminée, vérifiez que CUDA est correctement configuré en exécutant une commande comme nvcc --version dans votre terminal.

### Pipeline CI

Notre pipeline CI (Continuous Integration) s'exécute à chaque push sur la branche principale (main) ou à chaque pull request vers cette branche. Le pipeline utilise GitHub Actions pour exécuter plusieurs étapes :

1. Installation de Miniconda pour gérer les dépendances Python.
2. Linting du code Python avec Flake8 pour assurer la conformité aux normes de codage.
3. Exécution des tests unitaires avec Pytest pour vérifier le bon fonctionnement de l'application.
4. Construction et publication d'une image Docker sur DockerHub, avec des tags correspondant à la dernière version de la branche principale et à la version spécifique de la validation effectuée.




