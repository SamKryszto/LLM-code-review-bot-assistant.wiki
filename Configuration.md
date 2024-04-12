# Configuration de l'environnement

## Démarrage du LLM

our faire fonctionner le LLM de l'extension, nous avons besoin d'être capable d'exécuter des conteneurs Docker. Vous pouvez utilisé Docker desktop : https://www.docker.com/products/docker-desktop/ .

Vous devez build l'image avec la commande : 

```
docker build -t llm-bot --file Dockerfile .
```

Ensuite, vous devez exécuter votre image dans un conteneur. Vous pouvez le faire avec la commande :

```
docker run -v C:\Users\youruser\Documents\LOG795\models:\models --env-file .env --gpus all -p 80:80  llm-bot
```

Lorsque le conteneur est en exécution, il faut lancer le chargement du LLM avec la requête HTTP ```127.0.0.1/premierdem```.
Le LLM est opérationnel et peut recevoir les requêtes de l'extension. 

## Utilisation de l'extension Chrome

Il est possible de télécharger l'extension Chrome directement sur le Chrome Web Store ou de l'importer manuellement dans les extensions du fureteur Chrome en activant le mode développeur.

Par défaut, l'extension est activée et est utilisable sur les pages de Pull Request de GitHub. Les paramètres peuvent être modifiés dans l'onglet `Settings`.

L'extension nécessite un Personnal Access Token (GitHub) pour lire les répertoires GitHub et transmettre l'information nécessaire au LLM. 

Pour faire fonctionner l'extension, il suffit de fournir un Personnal Access Token et d'écrire un commentaire dans le champ désigné pour la Pull Request en question.

Il faut ensuite appuyer sur l'icone du Bot dans la boîte de commentaire pour activer la requête au LLM, Le LLM enverra alors une réponse dans une boîte connexe à la boîte de commentaire.

TODO : pas oublier de s'assurer que la version de l'extension dans la barre d'outils est celle du devmode et pas celle du chrome web store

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