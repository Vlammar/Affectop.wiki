## Installation de tomcat
Prérequis: 
- JDK 11
- Serveur Ubuntu 16.04
### Création de l'utilisateur Tomcat
```$ sudo groupadd tomcat```
```$ sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat```
### Tomcat installation
```$ cd /tmp```
```$ curl -O <adresse du tar.gz>```

Installation de tomcat dans /opt/tomcat
```$ sudo mkdir /opt/tomcat```
```$ sudo tar xzvf <nom du fichier>.tar.gz -C /opt/tomcat --strip-components=1```

Mise à jour des permissions
```$ cd /opt/tomcat```
Donne les droits de groupe à tomcat
```$ sudo chgrp -R tomcat /opt/tomcat```
```$     sudo chmod -R g+r conf
   $ sudo chmod g+x conf
```
```$ ```
