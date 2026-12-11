# Lab 6 : Jointures, Vues et Sous-requêtes

## Etape 1 : Introduction et Prérequis
Cette étape présente le lab : les jointures, les vues et les sous-requêtes. Les prérequis sont les bases du SQL et un environnement MySQL fonctionnel.

## Etape 2 : Mise en place du schéma de données
Création de la base de données `universite`, puis sélection de celle-ci avec la commande `USE`.

```sql
CREATE DATABASE universite;
USE universite;
```

![Etape 2](https://github.com/assiaettabit/lab6_sql/blob/main/etap2.png?raw=true)

### Création des tables
Création des 4 tables : ETUDIANT, PROFESSEUR, COURS et ENSEIGNEMENT. La table ENSEIGNEMENT relie COURS et PROFESSEUR grâce à deux clés étrangères.

![Création des tables](https://github.com/assiaettabit/lab6_sql/blob/main/etape2_tables1.png?raw=true)

Vérification avec `SHOW TABLES;` : les 4 tables sont bien créées.

![SHOW TABLES](https://github.com/assiaettabit/lab6_sql/blob/main/etape2_tables2.png?raw=true)
### Insertion des données de test
Les commandes `INSERT INTO` ajoutent des lignes dans les tables : 3 étudiants, 2 professeurs et 2 cours. Les `id` sont générés automatiquement grâce à `AUTO_INCREMENT`. Ensuite, `SELECT * FROM` permet de vérifier le contenu de chaque table.

```sql
INSERT INTO ETUDIANT (nom, email) VALUES
('Alice Martin', 'alice@univ.fr'),
('Bob Dupont', 'bob@univ.fr'),
('Charlie Leroy', 'charlie@univ.fr');

INSERT INTO PROFESSEUR (nom, email, departement) VALUES
('Prof. Smith', 'smith@univ.fr', 'Informatique'),
('Prof. Jones', 'jones@univ.fr', 'Mathématiques');

INSERT INTO COURS (titre, code, credits) VALUES
('Bases de Données', 'DB101', 5),
('Algèbre Linéaire', 'MATH201', 4);

SELECT * FROM ETUDIANT;
SELECT * FROM PROFESSEUR;
SELECT * FROM COURS;
```

![Insertion 1](https://github.com/assiaettabit/lab6_sql/blob/main/etape2_insert1.png?raw=true)

![Insertion 2](https://github.com/assiaettabit/lab6_sql/blob/main/etape2_insert2.png?raw=true)
