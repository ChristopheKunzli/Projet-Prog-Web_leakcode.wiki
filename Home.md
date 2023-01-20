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
Page profile | X
Possibilité aux utilisateurs<br> de proposer un nouveau problème | 

## Problèmes restants
* La présence de charactères spéciaux dans le code soumis peut causer des plantages
* Il n'y a pas de sécurité empêchant l'utilisateur de soumettre du code dangereux pour notre serveur

## Procédure de mise en service
1. Cloner le repo
2. git checkout develop (ou git switch develop)
3. Créer la base de données avec le script newDB.sql se trouvant à la racine du projet
4. Copierles fichiers ScriptDB.ps1, createsecurepass.ps1, password.txt dans votre dossier local "C:\ProjetWeb"
5. Dans PhpStorm, ajouter une nouvelle run configuration, utiliser PHP Built-in Web Server
6. Lancer la nouvelle configuration
7. Ouvrir un browser à l'addresse "http://localhost:80/" (80 est le port par défaut et peut être changé dans la run configuration)


## Conclusion

## Annexe
