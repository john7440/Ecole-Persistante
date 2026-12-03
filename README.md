# Ecole-Persistante

Exercice Python de gestion d’une école avec persistance MySQL. Le programme de démonstration affiche les cours, adresses, enseignants et élèves enregistrés. Les opérations de création, modification et suppression sont exercées dans la couche métier et les DAO, pas dans un menu interactif.

## Technologies et structure

- Python 3.12 ou plus récent : le DAO générique emploie la syntaxe `class Dao[T]`.
- MySQL et PyMySQL pour la persistance.
- `ecole/models/` : entités ; `ecole/daos/` : accès aux données ; `ecole/business/` : règles métier.
- [`bdd/ecole.sql`](bdd/ecole.sql) : schéma et données d’exemple.
- [`doc/`](doc/) : sujet et diagrammes UML.

## Installation et lancement

Installer PyMySQL dans un environnement virtuel dédié :

```bash
python -m pip install PyMySQL
```

Créer une base MySQL **vide** nommée `ecole`, puis importer le fichier depuis la racine du dépôt :

```bash
mysql -u utilisateur_local -p ecole < bdd/ecole.sql
```

Dans la commande, remplacer `utilisateur_local` par le compte MySQL local. Le dump contient des `DROP TABLE` : ne pas l’importer dans une base à conserver.

Adapter localement la connexion dans `ecole/daos/dao.py` (hôte, utilisateur, mot de passe) sans commiter de secrets. Lancer ensuite :

```bash
python -m ecole.main
```
