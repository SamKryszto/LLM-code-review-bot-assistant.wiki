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

### Hugging Face Transformers

Hugging Face Transformers est une bibliothèque open-source populaire qui fournit une interface simple et unifiée pour utiliser une grande variété de modèles de langage pré-entraînés, y compris des modèles pour la génération de texte, la classification, la traduction, etc.

### Pipeline CI/CD

Notre pipeline CI (Continuous Integration) CD (continuous deployment) s'exécute à chaque push sur la branche principale (main) ou à chaque pull request vers cette branche. Le fichier ```.github/workflows/build-test-app.yml``` contient le workflow pipeline CI/CD. Le pipeline a pour but de faire du linting, exécuter des tests et créer et publier l'image Docker vers DockerHub. Si vous désirez l'utiliser, vous devez éditer le fichier et ajouter quelques attributs manquants. On suggère fortement que vous gardiez votre nom d'utilisateur et votre mot de passe dans des Github Secrets et que vous les réutilisiez comme des variables. Assurez-vous que le workflow est activé dans le tab Actions.

Le répertoire tests ne contient aucuns tests, mais la librairie Pytest qui est utilisé détecte automatiquement les tests dans ce répertoire et les exécutent donc vous avez juste à ajouter des tests dans ce répertoire.

Pour plus d'informations sur les actions utilisées, veuillez consulter leurs documentations dans le GitHub Marketplace.

Le pipeline utilise GitHub Actions pour exécuter plusieurs étapes :

1. Installation de Miniconda pour gérer les dépendances Python.
2. Linting du code Python avec Flake8 pour assurer la conformité aux normes de codage.
3. Exécution des tests unitaires avec Pytest pour vérifier le bon fonctionnement de l'application.
4. Construction et publication d'une image Docker sur DockerHub, avec des tags correspondant à la dernière version de la branche principale et à la version spécifique de la validation effectuée.
5. Release check: Si un tag de release (version) est attaché au commit du pipeline, on passe à l’étape suivante.
6. L’extension chrome est mise à jour automatiquement sur le Chrome Extension Store.
