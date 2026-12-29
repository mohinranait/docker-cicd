# Docker + CI/CD notes

`docker ...` = terminal e. `nam: man` = `compose.yaml` file e.

## 1. Image

```bash
# Dockerfile theke image banao (shesher . = ei folder)
docker build -t my-next-app:v1 .

# Shob image dekho
docker images

# Image mucho (age container muchte hobe)
docker rmi my-next-app:v1
```

## 2. Container

```bash
# Image theke container chalao: -d background, -p PC_port:container_port
docker run -d --name next-app -p 3000:3000 my-next-app:v1

# Cholche emon container dekho (-a dile bondho gula o)
docker ps

# Log dekho, error hole shobar age eta
docker logs next-app

# Container er bhitore dhuko (ber hote: exit)
docker exec -it next-app sh

# Bondho kore mucho
docker rm -f next-app
```

## 3. Dockerfile

```dockerfile
# Dhap 1: build
FROM node:24-slim AS build
# Container er bhitore kajer folder
WORKDIR /app
# Age shudhu package file, jate npm ci cache hoy
COPY package*.json ./
# Lock file onujayi dependency install
RUN npm ci
# Baki code
COPY . .
# Production build
RUN npm run build

# Dhap 2: notun khali image, shudhu chalanor jinis (size choto hoy)
FROM node:24-slim
WORKDIR /app
ENV NODE_ENV=production
# Container er baire theke app e dhukte lage
ENV HOSTNAME=0.0.0.0
# Dhap 1 theke shudhu dorkari file
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
# Shudhu janay kon port, port khole na
EXPOSE 3000
# Container chalu hole eta chole
CMD ["node", "server.js"]
```

`next.config.ts` e `output: "standalone"` thaktei hobe, na hole dhap 2 fail korbe.

`.dockerignore` (egula image e dhukbe na):

```
node_modules
.next
.git
.env*
```

## 4. compose.yaml

```yaml
services:                       # er niche proti nam = ekta container
  app:
    build: .                    # Dockerfile diye image banao (server er file e ei line thakbe na)
    image: ghcr.io/mohinranait/my-next-app:v2   # registry/username/nam:version
    container_name: next-app    # optional
    ports:
      - "3000:3000"             # PC_port:container_port
    environment:
      # @db = database service er nam
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
    depends_on:
      db:
        condition: service_healthy   # db ready hole tobei app chalu
    restart: unless-stopped     # crash/reboot er por nije chalu

  db:
    image: postgres:17-alpine   # ready image, build lage na
    environment:                # ei 3 ta nam fixed, man .env theke ashe
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - db-data:/var/lib/postgresql/data   # container muchleo data thake
    healthcheck:                # proti 5s e check: database ready?
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      retries: 10
    restart: unless-stopped

volumes:
  db-data:                      # data rakhar jayga, container na
```

`.env` (compose.yaml er pashe, git e jabe na):

```
POSTGRES_USER=appuser
POSTGRES_PASSWORD=nijer_password
POSTGRES_DB=appdb
```

Space: bhitore gele 2 ta kore baran. Tab na. `:` ar `-` er pore ekta space.

## 5. Compose command

```bash
# File e bhul ache kina (output e password dekhay, share korben na)
docker compose config

# Build kore chalao
docker compose up -d --build

# Obostha dekho
docker compose ps

# Log dekho (ber hote Ctrl+C)
docker compose logs -f

# Container mucho, data thake
docker compose down

# Database er table dekho (user/db nam .env er moto)
docker compose exec db psql -U appuser -d appdb -c "\dt"
```

**`docker compose down -v` diben na:** database er data shoho muche jay.

## 6. Registry te push (GHCR)

Token (classic, `write:packages`): https://github.com/settings/tokens/new?scopes=write:packages

```bash
# Ekbar login, password er jaygay token
docker login ghcr.io -u mohinranait

# compose.yaml e tag baran (v2 -> v3), tarpor image banao
docker compose build app

# GitHub e pathao
docker compose push app
```

Protibar notun tag din, purano tag e lekhle rollback kora jay na.

## 7. Server e deploy

Server e lage shudhu `compose.yaml` (`build: .` chhara) ar `.env`. Code lage na.
Image private, tai server eo ekbar `docker login ghcr.io` lage.

```bash
# compose.yaml e notun tag diye image namao
docker compose pull

# Notun image diye chalao
docker compose up -d

# Thik ache kina dekho
docker compose ps
```

**Rollback:** `compose.yaml` e ager tag boshiye abar `pull` ar `up -d`.

## 8. CI: git push dile nije build + push

File: `.github/workflows/deploy.yml`

```yaml
name: Build and push

on:
  push:
    branches: [main]            # main e push hole cholbe

env:
  IMAGE: ghcr.io/mohinranait/my-next-app

jobs:
  build:
    runs-on: ubuntu-latest      # GitHub er khali Linux PC
    permissions:
      contents: read            # code pora
      packages: write           # image push kora
    steps:
      # Code namao
      - uses: actions/checkout@v7
      # Registry te login (GITHUB_TOKEN GitHub nije dey)
      - run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u ${{ github.actor }} --password-stdin
      # Image banao, tag = commit ID
      - run: docker build -t $IMAGE:${{ github.sha }} .
      # Image pathao
      - run: docker push $IMAGE:${{ github.sha }}
```

Ekbar korte hobe: package settings > Manage Actions access > repo add > role **Write**
https://github.com/users/mohinranait/packages/container/my-next-app/settings

```bash
# .env git e jabe na nishchit hon (output e .env ashbe)
git check-ignore .env

# Prothom bar GitHub e tola
git add .
git commit -m "Add Docker and CI"
git remote add origin https://github.com/mohinranait/docker-cicd.git
git push -u origin main
```

Erpor protibar shudhu `git add`, `git commit`, `git push`. Fol dekhben repo er **Actions** tab e.

## 9. Error hole

| Error | Karon / ki korben |
|---|---|
| `variable is not set` | `.env` nai ba bhul folder e |
| `container name ... already in use` | `docker rm -f next-app` |
| `port is already allocated` | 3000 port e onno kichu cholche, oita bondho korun |
| `token ... does not match expected scopes` | Token e `write:packages` nai |
| `db is unhealthy` | `docker compose logs db` dekhun |
| `yaml: line N` | Oi line er space ba `-` dekhun |

## Obostha

- [x] Image, container, Dockerfile, Compose, database
- [x] Registry te push, alada folder e pull kore chalano
- [ ] Section 8: GitHub Actions diye build + push
- [ ] Server e automatic deploy
