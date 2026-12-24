# RoomBook

API de réservation de salles (Flask) mise en conteneurs avec Docker Compose :
un proxy nginx, une API Python, une base PostgreSQL et un cache Redis.

## Lancer le projet

```bash
git clone https://github.com/Eljazou/roombook.git && cd roombook
cp .env.example .env
docker compose up -d
```

Entre la deuxième et la troisième commande, ouvrir `.env` et remplacer les valeurs
d'exemple. Avec le `DOCKERHUB_USER` du propriétaire de l'image, Compose la télécharge
depuis Docker Hub ; si elle est introuvable, il la construit depuis `./api`.

L'API répond ensuite sur <http://localhost:8000/salles>.

## Architecture

| Service | Image | Réseaux | Port publié |
|---|---|---|---|
| `proxy` | `nginx:alpine` | frontend | 8000 |
| `api` | `${DOCKERHUB_USER}/roombook-api:1.0` | frontend, backend | aucun |
| `db` | `postgres:16` | backend | aucun |
| `cache` | `redis:7-alpine` | backend | aucun |
| `adminer` (profil `outils`) | `adminer:6.3.2` | backend | 8080 |

Le proxy ne partage aucun réseau avec la base ni le cache : il ne peut joindre que l'API.
Les données sont conservées dans les volumes `pgdata` et `redisdata`.

## Commandes utiles

```bash
docker compose ps                        # état et santé des services
docker compose up -d --build             # reconstruire après une modification du code
docker compose --profile outils up -d    # ajouter Adminer (serveur : db)
docker compose down                      # arrêter en gardant les données
docker compose down -v                   # arrêter et effacer les données
```

Mise à l'échelle (nginx résout le nom `api` au démarrage, d'où le redémarrage du proxy) :

```bash
docker compose up -d --scale api=3
docker compose restart proxy
```

`init.sql` et le mot de passe ne sont pris en compte qu'à la création de la base :
après un changement, faire `docker compose down -v` (les données sont effacées).

## Publier l'image

```bash
docker login
docker compose build
docker compose push api
```
