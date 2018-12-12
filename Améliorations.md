Voici la liste d'amélioration possibles:
- Utilisation de File au lieu de InputStream dans excelReader (gain de performance)
- Terminer l'implémentation pour gérer plusieurs professeur, ajouter un SuperUser pouvant créer des tokens de profs à la demande.
- Améliorer la gestion de la base notamment en utilisant des jointures au lieu de sous requetes.
- Créer une factory pour tagChecker, actuellement une suite de if avec une liste de tags valides (suppression d'un problème OCP) 
- Générer les résultats sous la forme d'un fichier markdown pour les convertir en pdf, pour cela pandoc+latex faire pandoc file.md -s -o file.pdf, créer un script exécutant la commande
- Revoir la charte graphique du site.
- Trouver une solution plus élégante pour la réalisation des voeux.
- Améliorer l'algorithme de sélection (supprimer les cycles de taille>2 dans le graphe orienté G(V,A) defini par V:les étudiants  A:la relation 'prefere l'option de')

-Corriger les bugs majeurs de la version actuelle
 