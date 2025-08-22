
## Installation et tests

### Webstorm

Pour l'installation de l'IDE Webstorm, il suffit de se rendre sur le site officiel [Jetbrains](https://www.jetbrains.com/webstorm/) (producteur de l'IDE), afin de télécharger l'installateur.

Après l'installation de l'IDE, la version est affichée en haut à gauche de la page ou lors du lancement de l'application.

<img width="156" height="47" alt="image" src="https://github.com/user-attachments/assets/6eab8dfe-546b-4a0a-97cd-856ff82708f1" />

### Node.js

Pour l'installation de la plateforme de développement node.js, il suffit de se rendre sur le site oficiel de [Node.js](https://nodejs.org/fr/download), là ou les diffèrentes version de node.js sont disponible, la dernière version a pu être téléchargée de l'installateur de node.js (qui était séléctionnée par défaut et étant indiquée comme LTS.

<img width="488" height="107" alt="image" src="https://github.com/user-attachments/assets/34dbf4b8-12ca-4980-a919-deffd9272258" />

Pour vérifier l'installation ainsi que la version, il suffit de taper dans le terminal de commande la commande `node -v`.

<img width="153" height="48" alt="image" src="https://github.com/user-attachments/assets/438834fa-90d1-4b26-9ce6-6b91478cc6d1" />


### Git

Suite à une installation réalisée lors d'un autre cours, git était déja installé sur la machine, pour vérifier qu'il s'agissait bien d'une des versions souhaitée, la commande `git --version` permettant d'obtenir la version du logiciel a été entrée, celle-ci étant 2.45.1 (donc pas 2.51.0 ou ultérieure).

<img width="209" height="35" alt="image" src="https://github.com/user-attachments/assets/90c69d6c-5f0d-41ca-a1e2-3277a2360c81" />

Si le logiciel n'est pas encore installé ou que la version souhaitée n'est pas celle installée, il suffit de se rendre sur le site officiel de [Git-SCM](https://git-scm.com/) et de télécharger la dernière version de l'installateur git (la version LTS directement téléchargeable sur la page d'accueil)

<img width="218" height="38" alt="image" src="https://github.com/user-attachments/assets/e62cac3f-3e52-46ec-b40b-4de77b6aa3d6" />

### npm

Pour installer la dernière version du gestionnaire de paquets npm, il suffit de taper la commande `npm -install -g npm` trouvée sur le site officiel de [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).

<img width="473" height="121" alt="image" src="https://github.com/user-attachments/assets/b8d220ff-a9e2-4182-862f-1e571d2a2687" />

Ensuite, pour vérifier que npm soit bien installé et que se soit la version soit celle souhaitée, il suffit d'entrer la commande `npm -v`.

<img width="137" height="50" alt="image" src="https://github.com/user-attachments/assets/a1d03348-ce3c-48f2-b6c5-d4a275108f1a" />

Pour finir, pour obtenir le chemin d'accès de où sont globalement installés les packages, il suffit d'entrer la commande suivante `npm ls -g`

<img width="405" height="39" alt="image" src="https://github.com/user-attachments/assets/6fcc3609-d2d9-44dc-8384-a6ba553db18d" />

## Chemins d'accès 
| Logiciel | Chemins d'accès |
|---|---|
| node.js | C:\Users\ <UserName>\AppData\Roaming\npm\node_modules |
| npm | C:\Users\ <UserName>\AppData\Roaming\npm |
| webstorm | C:\Users\ <UserName>\AppData\Roaming\JetBrains\WebStorm2025.2 |
| Git | C:\Program Files\Git |

## Initialisation d'un projet et installation d'express

Après avoir cloner le dossier du repos sur le C:, création d'un projet à l’intérieur de celui-ci puis test d'un petit bout de code JS pour vérifier l'environnement de développement. 

De façon à installer express sur le projet, il suffit d'entrer la commande `npm install express --save` disponible sur le site officiel d'[express](https://expressjs.com/) qui permet d'installer sa dernière version.

Pour finir, afin que des fichiers lourds et inutiles soient installé sur le github, il suffit de créer un fichier nommé ".gitignore" dont le contenu ne va pas être pris en compte lors des commits suivants. Le fichier doit contenir les différents chemins d'accès des dossiers ne nécessitant pas d’être copiés sur le github, en l'occurrence, le dossier "node_modules" n'est pas nécessaire parce que le package qu'il contient sont indiqué dans le fichier "package-lock.json".

Pour tester que express soit bien fonctionnel sur le projet, un petit bout de code est disponible sur le site d'express qui permet de lancer l'application pour vérifier son fonctionnement:

```JS
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`)
})
```





