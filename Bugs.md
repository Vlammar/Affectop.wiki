## Bug majeur
- Upload depuis la page prof d'un fichier .xlsx retourne une IOexception (access denied)
- Problème de path  avec le fichier test.xlsx

## Bug mineur
- Nom ou Prénom ou adresse mail élève trop long provoque des erreurs dû à la taille fixée pour ces champs dans la base
- Si le fichier xlsx passé en argument ne respecte pas l'ordre du template va provoquer une exception à la lecture.
- Arrêt du serveur pendant l'envoie de mail => certains mails ne sont pas envoyés
- Perte de la favicon.ico au déploiement sur un nouveau serveur.
- favicon.ico change l'icone de tous les serveurs installés sur tomcat.
- Sélection des options: possibilité de sélectionner la même option avec plusieurs priorités.