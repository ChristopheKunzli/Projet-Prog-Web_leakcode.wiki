## Fonctionnalités

Fonctionnalité | Implémentée?
---|:---:
Page Home | X 
Page Problèmes | X
Page Problème | X
Champs texte pour écrire<br>du code | X
Soumettre une solution | X
Solution testée sur le serveur | X
Résultat du test s'affiche<br>sur la page Problème | X
Page login | X
Page signin | X
Page profile | X
previent si le joueur à reussi | X
Les utilisateurs peuvent proposer<br> des nouveaux problèmes | 

## Problèmes restants
* La présence de charactères spéciaux dans le code soumis peut causer des plantages
* Il n'y a pas de sécurité empêchant l'utilisateur de soumettre du code dangereux pour notre serveur
* Il si aucun des champs du login ne sont rempli il y a un petit bug
* Sur la page profile il y a quelque souci sur des données à double
* La charte du Moodboard n'as été respecté partout

## Procédure de mise en service
1. Cloner le repo
2. git checkout develop (ou git switch develop)
3. Créer la base de données avec le script newDB.sql se trouvant à la racine du projet
4. Copierles fichiers ScriptDB.ps1, createsecurepass.ps1, password.txt dans votre dossier local "C:\ProjetWeb"
5. Set la police d'execution de Powershell a unrestrited
6. Dans PhpStorm, ajouter une nouvelle run configuration, utiliser PHP Built-in Web Server
7. Lancer la nouvelle configuration
8. Ouvrir un browser à l'addresse "http://localhost:80/" (80 est le port par défaut et peut être changé dans la run configuration)


## Conclusion
### Conclusion commune: <br>
C'est un très bon projet qui a été motivant pour nous, l'aspect de jongler entre du Powershell et PHP. ça nous fait nous poser un large panel de question, qui allait de l'encodage des donnée jusqu'à l'appel de fonction dans une page donnée, voir la compilation de code source. 
C'était un vrai plaisir d'avoir une génération dynamique des pages web en fonction des entrée de notre db. <br>
Sur une note plus négative, nous avons mal estimé le temps nécessaire à implémenter certaines fonctionnalités ainsi que la charge administrative de ce genre de projet. Une expérience qui je suis sûr sera formatrice pour un TPI en développement. On comprend aussi la nécessité d'une planification, c'est très probablement une des raisons qui a rendu complexe l'implémentation de notre dernière feature. <br>
### Conclusion Pablo:<br>
C'est toujours un plaisir de travailler avec Christophe. 


## Annexe
### Inspiration pour le projet
https://leetcode.com

### Sources
www.w3schools.com <br>
https://stackoverflow.com/ <br>
https://getbootstrap.com/ <br>
ICT 151 de Mr Benzonana 
