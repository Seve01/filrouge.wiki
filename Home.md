# Première partie : SQL 

## Introduction concernant SQL

### Définition de SQL

SQL (Structured Query language) est un langage d'accès normalisé aux bases de données. Il n'est pas à proprement parlé un langage de programmation mais plutôt une interface standard permettant d'interagir avec les bases de données. Une base de données est un ensemble de données stockées et organisées pour que ces dernières soient facilement consultables, gérables et mises à jour. 
SQL a été crée en 1974 par Donald D. Chamberlin et Raymond F. Boyce.

### Les tables 
 
SQL est un langage relationnel puisque les bases de données sont constituées de tables. Chaque table est composé de lignes et de colonne permettant d'organiser les données. Chaque colonne correspond à un champs de données (des catégories d'information dîtes des attributs) et chaque ligne à un enregistrement. Le langage de définition de SQL permet de créer et de modifier les différentes bases de données et les tables.  

Exemple de tables de données

### Les requêtes
SQL est un langage de manipulation de données (LMD), il permet donc, à l'aide de requêtes de sélectionner, insérer, modifier ou supprimer des données dans une table. C'est donc grâce à ces requêtes, répondant à une syntaxe précise, que l'on manipule ces tables. ces requêtes vont interroger le serveur de la base de données.

Exemple de requêtes :

## Système de Gestion de Base de Données

### Introduction

Un Système de Gestion de Base de Données (SGBD) est un logiciel permettant la manipulation de la base de données.

Un exemple de SGBD est MySQL. MySQL est un serveur de base de données relationnelles utilisant le langage SQL et est accessible via de nombreux langages de programmations comme JAVA. Il a été crée en 1995 par l'entreprise MySQL AB.

### Historique des SGDB 
Diagrammes avec trois  grands points 
- 1970 naissances de SGBD
- 1979 naissance du langage SQL
- 1982 langage baptisé SQL

### Définitions
-Langage déclaratif et modèle relationnel
-Distinction entre SGBD et SGBR
     
### Types 
INTEGER :

Ce type permet de stocker des entiers signés codés sur 4 octets.
BIGINT :

Ce type permet de stocker des entiers signés codés sur 8 octets.
REAL :

Ce type permet de stocker des réels comportant 6 chiffres significatifs codés sur 4 octets.
DOUBLE PRÉCISION :

Ce type permet de stocker des réels comportant 15 chiffres significatifs codés sur 8 octets.
NUMERIC[(précision, [longueur])] :

Ce type de données permet de stocker des données numériques à la fois entières et réelles avec une précision de 1000 chiffres significatifs. longueur précise le nombre maximum de chiffres significatifs stockés et précision donne le nombre maximum de chiffres après la virgule.

CHAR(longueur) :

Ce type de données permet de stocker des chaînes de caractères de longueur fixe. longueur doit être inférieur à 255, sa valeur par défaut est 1.

VARCHAR(longueur) :

Ce type de données permet de stocker des chaînes de caractères de longueur variable. longueur doit être inférieur à 2000, il n'y a pas de valeur par défaut.

DATE :

Ce type de données permet de stocker des données constituées d'une date.
TIMESTAMP :

Ce type de données permet de stocker des données constituées d'une date et d'une heure.
BOOLEAN :

Ce type de données permet de stocker des valeurs Booléenne.
MONEY :

Ce type de données permet de stocker des valeurs monétaires.
TEXT :

Ce type de données permet de stocker des chaînes de caractères de longueur variable.

### Les mots clés

Les principales commandes SQL 
-SELECT - extracts data from a database
-UPDATE - updates data in a database
-DELETE - deletes data from a database
-INSERT INTO - inserts new data into a database
-CREATE DATABASE - creates a new database
-ALTER DATABASE - modifies a database
-CREATE TABLE - creates a new table
-ALTER TABLE - modifies a table
-DROP TABLE - deletes a table
-CREATE INDEX - creates an index (search key)
-DROP INDEX - deletes an index



### Connexion à une BDD





