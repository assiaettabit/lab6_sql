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
## Etape 3 : Introduction aux Jointures SQL
Une jointure (`JOIN`) combine les lignes de plusieurs tables selon une relation entre elles. La table `INSCRIPTION` relie les étudiants aux cours. La requête `INNER JOIN` retourne uniquement les lignes qui ont une correspondance dans toutes les tables : un étudiant sans inscription n'apparaît pas dans le résultat.

```sql
CREATE TABLE INSCRIPTION (
    etudiant_id INT,
    cours_id INT,
    note DECIMAL(3,1),
    PRIMARY KEY (etudiant_id, cours_id),
    FOREIGN KEY (etudiant_id) REFERENCES ETUDIANT(id),
    FOREIGN KEY (cours_id) REFERENCES COURS(id)
);

SELECT e.nom, c.titre
FROM ETUDIANT e
INNER JOIN INSCRIPTION i ON e.id = i.etudiant_id
INNER JOIN COURS c ON i.cours_id = c.id;
```

![INNER JOIN](https://github.com/assiaettabit/lab6_sql/blob/main/etape3_innerjoin.png?raw=true)
## Etape 4 : Maîtriser les Jointures Externes
Le `LEFT JOIN` retourne toutes les lignes de la table de gauche (ETUDIANT), même sans correspondance dans la table de droite. Dans ce cas, les colonnes de la table de droite valent `NULL`. Avec `WHERE c.id IS NULL`, on identifie les étudiants qui ne sont inscrits à aucun cours. La différence avec `INNER JOIN` : celui-ci ignore les étudiants sans inscription.

```sql
SELECT e.nom, c.titre
FROM ETUDIANT e
LEFT JOIN INSCRIPTION i ON e.id = i.etudiant_id
LEFT JOIN COURS c ON i.cours_id = c.id;

SELECT e.nom
FROM ETUDIANT e
LEFT JOIN INSCRIPTION i ON e.id = i.etudiant_id
LEFT JOIN COURS c ON i.cours_id = c.id
WHERE c.id IS NULL;
```

![LEFT JOIN](https://github.com/assiaettabit/lab6_sql/blob/main/etape4_leftjoin.png?raw=true)
## Etape 5 : Jointures Multi-tables et Conditions Complexes
Les requêtes réelles relient souvent plus de deux tables. La première requête chaîne quatre jointures (ETUDIANT, INSCRIPTION, COURS, ENSEIGNEMENT, PROFESSEUR) pour savoir quel professeur enseigne le cours suivi par chaque étudiant. Des alias courts (`e`, `i`, `c`, `ens`, `p`) rendent la requête lisible. La deuxième requête utilise une condition avancée dans `WHERE` (`c.credits > 4`). Les résultats sont vides car les tables INSCRIPTION et ENSEIGNEMENT ne contiennent pas encore de données.

```sql
SELECT
    e.nom AS etudiant,
    c.titre AS cours,
    p.nom AS professeur
FROM ETUDIANT e
JOIN INSCRIPTION i ON e.id = i.etudiant_id
JOIN COURS c ON i.cours_id = c.id
JOIN ENSEIGNEMENT ens ON c.id = ens.cours_id
JOIN PROFESSEUR p ON ens.professeur_id = p.id;

SELECT e.nom, c.titre
FROM ETUDIANT e
JOIN INSCRIPTION i ON e.id = i.etudiant_id
JOIN COURS c ON i.cours_id = c.id
WHERE c.credits > 4;
```

![Jointures multi-tables](https://github.com/assiaettabit/lab6_sql/blob/main/etape5_multijointures.png?raw=true)

SELECT * FROM COURS;
```

![Insertion 1](https://github.com/assiaettabit/lab6_sql/blob/main/etape2_insert1.png?raw=true)

![Insertion 2](https://github.com/assiaettabit/lab6_sql/blob/main/etape2_insert2.png?raw=true)
## Etape 6 : Création et Utilisation des Vues
Une vue est une table virtuelle définie par une requête SQL : elle ne stocke pas de données, les résultats sont calculés à chaque interrogation. La vue `VUE_ETUDIANT_COURS` affiche chaque étudiant avec le nombre de cours qu'il suit. Une fois créée, elle s'interroge comme une table normale. Ici, tous les étudiants ont 0 cours car la table INSCRIPTION est vide, donc le filtre `nombre_cours > 1` ne retourne aucune ligne.

```sql
CREATE VIEW VUE_ETUDIANT_COURS AS
SELECT
    e.id,
    e.nom,
    COUNT(i.cours_id) AS nombre_cours
FROM ETUDIANT e
LEFT JOIN INSCRIPTION i ON e.id = i.etudiant_id
GROUP BY e.id, e.nom;

SELECT * FROM VUE_ETUDIANT_COURS;

SELECT * FROM VUE_ETUDIANT_COURS WHERE nombre_cours > 1;
```

![Vue](https://github.com/assiaettabit/lab6_sql/blob/main/etape6_vue.png?raw=true)

## Etape 7 : Vues Complexes et Mises à Jour
Une vue qui contient une agrégation (`AVG`, `COUNT`) ou un `GROUP BY` est en lecture seule : toute tentative d'insertion ou de mise à jour échouera. La vue `VUE_NOTES_MOYENNES` calcule la moyenne des notes par étudiant. Quand la logique métier change, `ALTER VIEW` permet de modifier la définition d'une vue : ici, `VUE_ETUDIANT_COURS` est modifiée pour ajouter la colonne `email`. Le résultat de `VUE_NOTES_MOYENNES` est vide car la table INSCRIPTION ne contient pas encore de données.

```sql
CREATE VIEW VUE_NOTES_MOYENNES AS
SELECT
    e.nom,
    AVG(i.note) AS moyenne
FROM ETUDIANT e
JOIN INSCRIPTION i ON e.id = i.etudiant_id
GROUP BY e.nom;

SELECT * FROM VUE_NOTES_MOYENNES;

ALTER VIEW VUE_ETUDIANT_COURS AS
SELECT
    e.id,
    e.nom,
    e.email,
    COUNT(i.cours_id) AS nombre_cours
FROM ETUDIANT e
LEFT JOIN INSCRIPTION i ON e.id = i.etudiant_id
GROUP BY e.id, e.nom, e.email;

SELECT * FROM VUE_ETUDIANT_COURS;
```

![Vues complexes](https://github.com/assiaettabit/lab6_sql/blob/main/etape7_vues.png?raw=true)


## Etape 8 : Introduction aux Sous-requêtes
Une sous-requête est une requête SQL imbriquée à l'intérieur d'une autre requête. Il existe trois types : scalaires (une seule valeur), de listes (avec IN et NOT IN) et corrélées (dépendantes de la ligne courante de la requête externe). Cette requête trouve les étudiants dont la note est supérieure à la moyenne globale : la sous-requête interne calcule la moyenne avec AVG, et la requête externe filtre les étudiants selon ce résultat. Le résultat est vide car la table INSCRIPTION ne contient pas encore de données.

![Sous-requête](https://github.com/assiaettabit/lab6_sql/blob/main/etape8_sousrequete.png?raw=true)
## Etape 9 : Sous-requêtes avec IN et NOT IN
Les opérateurs IN et NOT IN sont utilisés avec des sous-requêtes pour vérifier l'appartenance d'une valeur à un ensemble de résultats. La première requête (IN) retourne les étudiants inscrits au cours « Bases de Données » (code DB101) : le résultat est vide car la table INSCRIPTION ne contient pas encore de données. La deuxième requête (NOT IN) retourne les étudiants non inscrits à ce cours : les trois étudiants apparaissent. Attention : NOT IN peut donner des résultats inattendus si la sous-requête retourne des valeurs NULL, NOT EXISTS est alors préférable.

![IN et NOT IN](https://github.com/assiaettabit/lab6_sql/blob/main/etape9_in_notin.png?raw=true)
## Etape 10 : Sous-requêtes Corrélées
Une sous-requête corrélée fait référence à une colonne de la table externe : elle est exécutée une fois pour chaque ligne de la requête externe. Cette requête retourne les étudiants qui ont obtenu la note maximale dans chaque cours : la sous-requête calcule MAX(note) pour le cours courant (c.id). Les sous-requêtes corrélées sont généralement plus lentes que les jointures équivalentes, mais utiles quand la logique de filtrage est complexe. Le résultat est vide car la table INSCRIPTION ne contient pas encore de données.

![Sous-requête corrélée](https://github.com/assiaettabit/lab6_sql/blob/main/etape10_correlee.png?raw=true)

## Etape 11 : Sous-requêtes dans la Clause SELECT
Les sous-requêtes peuvent être utilisées directement dans la clause SELECT pour calculer une valeur pour chaque ligne du résultat, sans effectuer de jointure. La première requête affiche le nombre de cours suivis par chaque étudiant grâce à une sous-requête COUNT. La deuxième requête obtient le même résultat avec un LEFT JOIN et un GROUP BY. Les deux requêtes produisent le même résultat (0 cours pour chaque étudiant car la table INSCRIPTION est vide) : la sous-requête est souvent plus intuitive, mais la jointure avec GROUP BY est généralement plus performante sur de grandes tables.

![Sous-requête dans SELECT](https://github.com/assiaettabit/lab6_sql/blob/main/etape11_select.png?raw=true)


## Etape 12 : Optimisation des Requêtes Complexes
Les requêtes avec jointures et sous-requêtes peuvent devenir lentes si elles ne sont pas optimisées. Des index ont été créés sur les colonnes utilisées dans les jointures et les filtres (INSCRIPTION.etudiant_id, INSCRIPTION.cours_id et COURS.code). La commande EXPLAIN permet de voir comment le SGBD exécute la requête : tables utilisées, types de jointures et index utilisés, ce qui aide à identifier les goulots d'étranglement. Bonnes pratiques : préférer les jointures pour fusionner des données, utiliser les sous-requêtes pour les filtres basés sur des agrégations, et éviter les sous-requêtes corrélées quand une jointure équivalente existe.

![Optimisation](https://github.com/assiaettabit/lab6_sql/blob/main/etape12_optimisation.png?raw=true)

## Etape 13 : Résumé et Conclusion
Ce lab a couvert les fondamentaux des jointures, des vues et des sous-requêtes en SQL. INNER JOIN sert aux correspondances exactes et LEFT JOIN conserve les données d'une table même sans correspondance. Les vues encapsulent les requêtes complexes pour simplifier le code et améliorer la maintenabilité. Les sous-requêtes servent aux filtres basés sur des résultats intermédiaires, en faisant attention aux performances des sous-requêtes corrélées.
