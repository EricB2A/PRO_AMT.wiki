# Choix technologiques
Nous résumons ici rapidement la stack technologique utilisé. 

## Serveur applicatif
**Tomcat Embedded**

Avantages : 
- Serveur de base livré avec Spring Boot
- Inclus dans l'artéfact, le serveur est lancé en même temps que l'application

Alternatives : 
- Tomcat
- Jetty
- WebSphere
- WebLogic
- JBoss

## Framework back-end
**Spring Boot**

Avantages :
- Accès facile à de la documentation
- Vagues connaissances initiales 
- Java

Inconvénients :
- Beaucoup de code "magique"
- Java

## SGBD
**MySQL**

Avantages
- Largement supporté (connector disponible sur Maven)
- Connu 
- Documentation existante

Inconvéniens : 
- Scalabilité difficile
- Transactions pas toujours efficace


Alternatives : 
- PostgreSQL
- SQLite
- MariaDB 
- CouchBase (non-relationnel)