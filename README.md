# Projet e-commerce MedusaJS + Frontend Next.js

Ce projet repose sur deux services :

* Un **backend MedusaJS** (API headless, admin dashboard, gestion des commandes/produits)
* Un **frontend Next.js** (boutique en ligne, storefront)

L'ensemble est orchestré via Docker Compose avec PostgreSQL pour la persistance des données et Redis pour le cache/les événements.

## Stack technique

| Service    | Techno                | Port (local) |
|------------|------------------------|---------------|
| Backend    | MedusaJS 2.8.3 (Node/TypeScript) | http://localhost:9004 |
| Frontend   | Next.js 15 (React 19)  | http://localhost:8003 |
| PostgreSQL | postgres:15-alpine     | 5432 (interne au réseau Docker) |
| Redis      | redis:7-alpine         | 6379 (interne au réseau Docker) |

## Prérequis

* [Docker](https://docs.docker.com/get-docker/) et Docker Compose
* Node.js et Yarn (facultatif, uniquement si tu veux lancer les services hors Docker)

## Structure du projet

```
.
├── backend/            # API MedusaJS
│   ├── src/            # Modules, routes, workflows Medusa
│   ├── Dockerfile
│   └── .env.template
├── frontend/            # Storefront Next.js
│   ├── src/
│   ├── Dockerfile
│   └── .env.template
└── docker-compose.yml   # Orchestration des 4 services (postgres, redis, backend, frontend)
```

## Étape 1 : Remplir les fichiers `.env`

### Backend (`./backend/.env`)

Crée un fichier `.env` en copiant le `.env.template` dans le dossier `backend` avec :

```env
DATABASE_URL=postgres://medusa_user:medusa_password@postgres:5432/medusa_db
```

> Cette URL permet à Medusa de se connecter à PostgreSQL via Docker.

---

### Frontend (`./frontend/.env`)

Crée un fichier `.env` en copiant le `.env.template` dans le dossier `frontend` avec :

```env
MEDUSA_BACKEND_URL=http://localhost:9000
NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY=
```

> La valeur de `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` sera renseignée **plus tard** (voir étape 4).

---

## Étape 2 : Démarrer l’environnement

Dans le dossier racine :

```bash
docker-compose up --build
```

Lance tous les containers :

* PostgreSQL
* Redis
* Backend MedusaJS
* Frontend Next.js

Une fois les containers démarrés, les services sont accessibles sur :

* Backend / Admin Medusa : http://localhost:9004/app
* Frontend (boutique) : http://localhost:8003

---

## Étape 3 : Générer une clé API publique (publishable key)

Connecte-toi à la base PostgreSQL depuis Docker :

```bash
docker compose exec postgres /bin/sh
```

Puis dans le shell du container :

```bash
psql -U medusa_user -d medusa_db
```

Une fois connecté au shell PostgreSQL (`psql`), exécute :

```sql
SELECT * FROM api_key;
```

Repère la valeur de la colonne `token` (ex: `pk_test_123456...`).

---

## Étape 4 : Coller la `publishable key` dans le frontend

Retourne dans le fichier `.env` du frontend (`./frontend/.env`) et colle la clé :

```env
NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY=pk_test_123456...
```

---

## Bonus : Création d’un compte admin (si pas déjà fait)

Si tu veux accéder à l’admin de Medusa :

```bash
docker compose exec backend sh
npx medusa user --email admin@admin.com --password admin
```

Puis connecte-toi via le dashboard avec :

* Email : `admin@admin.com`
* Password : `admin`

---

## Commandes utiles

```bash
# Arrêter les containers (sans supprimer les volumes)
docker-compose down

# Arrêter les containers et supprimer les données PostgreSQL
docker-compose down -v

# Suivre les logs d'un service en particulier
docker-compose logs -f backend
docker-compose logs -f frontend

# Relancer un seul service
docker-compose up --build backend
```

---

## Dépannage

* **Le frontend n'affiche aucun produit / erreur 401** : vérifie que `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` est bien renseignée dans `./frontend/.env` (voir étape 3-4), puis redémarre le container frontend.
* **`docker-compose up` échoue sur la base de données** : assure-toi qu'aucun autre service local n'utilise déjà les ports 5432, 6379, 9004 ou 8003.
* **Modifs de code non prises en compte** : les dossiers `backend/` et `frontend/` sont montés en volume, un simple redémarrage du container concerné suffit en général (`docker-compose restart backend`).

---