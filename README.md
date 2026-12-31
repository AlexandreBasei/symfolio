# Symfolio
Symfolio est une application web de portfolio étudiant développée avec Symfony. Elle permet aux étudiants de présenter leurs projets, aux enseignants de les noter et aux administrateurs de gérer les utilisateurs, les IUT et les apprentissages critiques.
## Fonctionnalités
- Inscription et authentification des utilisateurs
- Trois rôles : étudiant, enseignant et administrateur
- Création, modification et suppression de projets
- Téléversement d'images pour les projets et les profils
- Association des projets à des IUT et à des apprentissages critiques
- Évaluation des projets avec une note et un commentaire
- Profils détaillés pour les étudiants et les enseignants
- Recherche de projets
- Interface d'administration
## Stack technique
- PHP 8.1+
- Symfony 6.1
- Doctrine ORM et migrations
- Twig
- MySQL/MariaDB ou PostgreSQL
- PHPUnit
- JavaScript et CSS
## Prérequis
- PHP 8.1 ou supérieur
- Composer
- Une base de données MySQL/MariaDB (configuration par défaut) ou PostgreSQL
- Symfony CLI, optionnel mais recommandé
- Les extensions PHP habituelles requises par Symfony et Doctrine
## Installation
1. Installer les dépendances :
   ```bash
   composer install
   ```
2. Créer `.env.local` à la racine du projet et y définir les variables d'environnement nécessaires, par exemple :
   ```dotenv
   APP_ENV=dev
   APP_SECRET=replace-with-a-random-secret
   DATABASE_URL="mysql://root:@127.0.0.1:3306/symfolio?serverVersion=mariadb-10.4.27&charset=utf8mb4"
   ```
   Générez une valeur aléatoire pour `APP_SECRET`, adaptez `DATABASE_URL` à votre base de données et ne publiez pas `.env.local`. Pour PostgreSQL, utilisez une URL telle que `postgresql://app:password@127.0.0.1:5432/app?serverVersion=15&charset=utf8`.
3. Créer la base de données :
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```
4. Vider le cache et installer les ressources publiques :
   ```bash
   php bin/console cache:clear
   php bin/console assets:install
   ```
## Lancement
Avec Symfony CLI :
```bash
symfony server:start
```
Avec le serveur PHP intégré :
```bash
php -S 127.0.0.1:8000 -t public
```
Puis ouvrir `http://127.0.0.1:8000`.
## Docker
Le dépôt contient une configuration Docker Doctrine avec un service PostgreSQL :
```bash
docker compose up -d
```
Le service utilise les variables `POSTGRES_DB`, `POSTGRES_USER` et `POSTGRES_PASSWORD`, avec `app` et `!ChangeMe!` comme valeurs par défaut. Configurez `DATABASE_URL` pour joindre ce conteneur depuis l'application locale.
## Rôles
- `ROLE_ETUDIANT` : consulter les profils, publier et gérer ses projets.
- `ROLE_PROF` : consulter les profils et noter les projets.
- `ROLE_ADMIN` : bénéficier des droits étudiant et enseignant, puis gérer les utilisateurs, les IUT et les apprentissages critiques.
## Principales routes
| Route | Description |
| --- | --- |
| `/` | Accueil et liste des projets |
| `/login` | Connexion |
| `/register` | Inscription |
| `/profil/{id}` | Profil utilisateur |
| `/projets/add` | Ajout d'un projet |
| `/adminpanel` | Tableau d'administration |
| `/search/{nom}` | Recherche de projets |
## Téléversements
Les images sont enregistrées dans `public/images`. Le paramètre Symfony `image_directory` pointe vers ce dossier. Les noms ajoutés au serveur sont générés avec le nom du fichier, un identifiant unique et son extension.
## Tests
Exécuter la suite PHPUnit :
```bash
php bin/phpunit
```
## Structure du projet
```text
config/       Configuration Symfony, Doctrine et sécurité
migrations/   Migrations de la base de données
public/       Point d'entrée, assets, CSS, JavaScript et images
src/          Contrôleurs, entités, formulaires, repositories et sécurité
templates/    Vues Twig
tests/        Tests PHPUnit
```
## Licence
Ce projet utilise une licence propriétaire. Aucun usage, redistribution ou modification n'est autorisé sans l'accord du titulaire des droits.
