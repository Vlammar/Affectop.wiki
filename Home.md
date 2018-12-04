
![Logo](https://cdn.discordapp.com/attachments/495629912481464330/511152606593155083/logo.png)


# Qu'est ce qu'Affectop?
  Affectop est un service permettant de réaliser les affectations des options choisies par les étudiants de l'université AMU au cours de leur année scolaire, le service nécessite un serveur Ubuntu 16.04 avec tomcat 9 d'installé dessus ainsi que mysql.
L'accès au service se réalise avec votre navigateur favoris, les fichiers de configurations sont les suivants:

Un enseignant peut :
* Créer une nouvelle promotion LIEN VERS CREATION PROMOTION
* Ajouter des options pour une promotion d'une année LIEN VERS AJOUT OPTION
* Personnaliser les mails envoyé aux étudiants et à la scolarité LIEN VERS PERSONALISATION MAIL
* Ajouter des étudiants 
* Indiquer si les étudiants sont redoublants et quelles matières on été validées

Un étudiant peut:
* Ordonner les options

Seul l'administrateur système avec l'accès au fichiers de configuration peut: 
Ajouter un enseignant
```mermaid
sequenceDiagram
Alice ->> Bob: Hello Bob, how are you?
Bob-->>John: How about you John?
Bob--x Alice: I am good thanks!
Bob-x John: I am good thanks!
Note right of John: Bob thinks a long<br/>long time, so long<br/>that the text does<br/>not fit on a row.

Bob-->Alice: Checking with John...
Alice->John: Yes... John, how are you?
```