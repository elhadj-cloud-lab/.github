# elhadj-cloud-lab

Lab microservices full-stack : authentification JWT, API REST produits/catégories, frontend Angular, déploiement Kubernetes GitOps.

## Architecture

```
                    ┌─────────────────────┐
                    │    produits_front    │
                    │  Angular 21 · :4200  │
                    └────────┬────────────┘
                             │ HTTP
              ┌──────────────┴──────────────┐
              │                             │
   ┌──────────▼──────────┐    ┌─────────────▼──────────┐
   │ authentification-   │    │      produit_back       │
   │     service         │    │   Spring Boot · :8081   │
   │ Spring Boot · :8080 │    │   /api/produit          │
   │ /users              │    │   /api/categorie        │
   └──────────┬──────────┘    └─────────────┬───────────┘
              │                             │
   ┌──────────▼──────────┐    ┌─────────────▼──────────┐
   │    postgres-auth    │    │   postgres-produit      │
   │    PostgreSQL :5432 │    │   PostgreSQL :5432      │
   └─────────────────────┘    └────────────────────────┘
              │
   ┌──────────▼──────────┐
   │       Redis         │
   │       :6379         │
   └─────────────────────┘
```

## Projets

| Projet | Stack | Port | Rôle |
|---|---|---|---|
| [`authentification-service`](https://github.com/elhadj-cloud-lab/authentification_service) | Spring Boot 3.4 · JWT · Redis · PostgreSQL | `8080` | Login, register, JWT, refresh tokens, stats admin |
| [`produit_back`](https://github.com/elhadj-cloud-lab/produit_back) | Spring Boot 3.5 · OpenAPI · MapStruct · PostgreSQL | `8081` | API produits, catégories, images |
| [`produits_front`](https://github.com/elhadj-cloud-lab/produits_front) | Angular 21 · Bootstrap 5 · Chart.js | `4200` | SPA frontend, tableau de bord admin |
| [`deployment_k8s`](https://github.com/elhadj-cloud-lab/deployment_k8s) | Helm · ArgoCD · Kustomize · Sealed Secrets | — | GitOps : DEV + PROD |

## Lancer en local — Docker Compose (recommandé)

### Prérequis

- Docker Desktop (avec WSL 2 sous Windows) ou Docker Engine sous Linux
- Git

### 1 — Configurer l'environnement

```bash
# Copier le fichier d'exemple (une seule fois)
cp .env.example .env
```

Le fichier `.env` contient des valeurs fonctionnelles pour le dev local. Il n'est pas nécessaire de les modifier.

### 2 — Lancer tout le stack

```bash
docker compose up --build
```

> Le premier build prend ~5 minutes (téléchargement des images Maven/Node).
> Les builds suivants sont rapides grâce au cache Docker.

### 3 — Accéder à l'application

| Service | URL | Description |
|---|---|---|
| Application | `http://localhost` | Frontend Angular + API via nginx |
| Maildev | `http://localhost:1080` | Boîte mail locale (emails d'inscription) |

### Commandes utiles

```bash
# Lancer en arrière-plan
docker compose up -d --build

# Voir les logs d'un service
docker compose logs -f auth-service
docker compose logs -f produit-back

# Arrêter et supprimer les conteneurs
docker compose down

# Arrêter ET supprimer les volumes (reset BDD)
docker compose down -v

# Rebuilder un seul service
docker compose up --build auth-service
```

### Architecture Docker Compose

```
http://localhost (port 80)
        │
    ┌───▼────────────────────────────────┐
    │           nginx (reverse proxy)    │
    │  /users/* → auth-service:8080      │
    │  /api/*   → produit-back:8081      │
    │  /*       → produits-front:80      │
    └───┬────────────┬────────────┬──────┘
        │            │            │
  ┌─────▼─────┐ ┌───▼────┐ ┌────▼──────────┐
  │auth-service│ │produit-│ │produits-front │
  │  :8080    │ │back    │ │    :80        │
  └─────┬─────┘ │:8081   │ └───────────────┘
        │       └───┬────┘
  ┌─────▼─────┐     │       ┌──────────────┐
  │postgres-  │ ┌───▼────┐  │   maildev    │
  │auth :5432 │ │postgres│  │  :1025/:1080 │
  └───────────┘ │produit │  └──────────────┘
                │:5432   │
                └────────┘
                      ↕
                   redis:6379
                (partagé par les deux backends)
```

---

## Lancer en local — Sans Docker (dev natif)

### Prérequis

- Java 21 + Maven
- Node.js 20+ + npm
- Docker (pour PostgreSQL + Redis uniquement)

### Infrastructure minimale

```bash
docker run -d --name postgres-auth \
  -e POSTGRES_DB=auth_db -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 postgres:15-alpine

docker run -d --name postgres-produit \
  -e POSTGRES_DB=produit_db -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres \
  -p 5433:5432 postgres:15-alpine

docker run -d --name redis -p 6379:6379 redis:7-alpine
```

### Backends

```bash
# Auth service
cd authentification-service
export JWT_SECRET=dev-secret-change-me
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/auth_db
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=postgres
export MAIL_USERNAME=your@email.com
export MAIL_PASSWORD=your-app-password
mvn spring-boot:run

# Produit back (autre terminal)
cd produit_back
export JWT_SECRET=dev-secret-change-me
mvn spring-boot:run
```

### Frontend

```bash
cd produits_front
npm install
npm start        # http://localhost:4200
```

## Comptes par défaut

Un `DatabaseInitializer` crée automatiquement au démarrage de l'auth-service :

| Utilisateur | Mot de passe | Rôle |
|---|---|---|
| `admin` | (voir init) | `ADMIN` |
| `user` | (voir init) | `USER` |

## Fonctionnalités

- Authentification JWT stateless avec refresh token
- Blacklist Redis des tokens révoqués
- Vérification d'email à l'inscription
- Gestion produits / catégories / images (ADMIN)
- **Tableau de bord admin** : statistiques de connexion en temps réel avec graphiques
- CI/CD GitHub Actions → GHCR → ArgoCD
- Déploiement Kubernetes DEV + PROD via Helm

## CI/CD

Chaque dépôt possède `.github/workflows/deploy.yaml` :

- **PR → `develop`** : build + tests + docker build
- **Push → `main`** : push image `dev-<sha>` + mise à jour GitOps DEV
- **Push → `prod`** : push image `prod-<sha>` + attestation SBOM + mise à jour GitOps PROD
