## Création du projet

Documentation: [Jetbrains](https://www.jetbrains.com/help/webstorm/developing-node-js-applications.html#ws_node_quick_start)

Créer un projet Express peut directement être fait sur lors de la création du projet directement sur l'IDE Webstorm. Tout d'abord, il suffit de commencer la création d'un nouveau projet puis de se rendre dans la section "Express". Si [Node.js](https://nodejs.org/fr) est déja installé, sa version s'affichera normalement dans la section "Node interpreter". Si node doit être installé, il suffit de sélectionner "dowload" dans cette même section et de sélectionner la version souhaitée (la dernière LTS est normalement sélectionnée par défaut). Puis il suffit ensuite de lancer le projet.

<img width="805" height="443" alt="image" src="https://github.com/user-attachments/assets/40fc1585-612f-484d-93d8-3d757e59c42d" />

## Initialisation du projet

Ensuite, afin que des fichiers lourds et inutiles soient installé sur le github, il suffit de créer un fichier nommé ".gitignore" dont le contenu ne va pas être pris en compte lors des commits suivants. Le fichier doit contenir les différents chemins d'accès des dossiers ne nécessitant pas d’être copiés sur le github, en l'occurrence, le dossier "node_modules" n'est pas nécessaire parce que le package qu'il contient sont indiqué dans le fichier "package-lock.json".

## Tests du projet

Pour vérifier le bon fonctionnement du projet, il suffit de le lancer et de se rendre sur le localhost du port entré dans le projet (par défaut 3000). 





