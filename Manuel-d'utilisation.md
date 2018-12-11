# **Utilisation de base :** 
Le service Affectop comprends trois utilisateurs différents : Etudiants, Professeurs et un superUSer.

## Manuel d'utilisation pour les étudiants : 
Après avoir reçu un mail avec un token unique attribué, l'étudiant arrivera sur la page d'accueil du site réservée aux élèves. Il aura alors un aperçu des options disponibles ainsi que leurs description, qu'il devra classer par ordre de préférence, et valider ses choix. Ceux-ci seront alors envoyés dans la base de donnée afin d'être utilisés par l'algorithme d'affectation des options dans un second temps.


## Manuel d'utilisation pour les professeurs : 
Après avoir reçu un mail avec un token unique attribué, l'enseignant arrivera sur la page d'accueil du site réservée aux enseignants. L'enseignant concerné devra alors fournir une liste d'élèves sous forme d'un fichier XLSX qui devra respecter le format suivant: 
 
_Nom | Prenom | Carte | Etape | Nom de l'étape | VET | Année | Courriel_

Une fois la liste d'élèves ajoutée, il passera à la page suivante où il devra ajouter les options en spécifiant le nombre de groupes de l'option concernée, le nom de l'option, une description de l'option, ainsi que le mail de l'enseignant responsable de l'option.
Ensuite, une fois les options concernées ajoutées, l'enseignant devra pour chaque élève si une option a déjà été validée ou pas ( notamment pour les élèves redoublants ).
Il arrivera ensuite sur la page récapitulatif avec la liste des élèves concernés par l'option,  la liste des options, ainsi que le mail modifiable par le professeur qui sera envoyé aux élèves afin qu'ils puissent trier les options par ordre de préférence.
Enfin, on arrive sur la page _aperçu_ qui sera mise à jour à chaque fois qu'un élève validera ses préférences d'options.
Une fois que tous les élèves ont mis leurs préférences, l'enseignant pourra alors lancer l'algorithme d'affectation. 
Quand  l'algorithme aura attribué automatiquement les options à chaque élève, l'enseignant pourra alors écrire et envoyer un mail à chaque étudiant et au secrétariat afin de confirmer l'affectation des options. 

## Manuel d'utilisation pour le superUser : 
Le superUser peut générer un token pour un professeur.