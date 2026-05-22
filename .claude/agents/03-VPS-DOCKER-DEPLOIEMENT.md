# 03 — VPS, Docker & Déploiement en production

> Guide pas-à-pas depuis l'achat du VPS Hostinger jusqu'à la mise en production avec CI/CD GitHub Actions, Traefik (TLS Let's Encrypt), **PostgreSQL dockerisé en local** et monitoring de base.

---

## Sommaire

1. [Choix du VPS Hostinger pour le MVP](#1-choix-du-vps-hostinger-pour-le-mvp)
2. [Préparation initiale du VPS](#2-préparation-initiale-du-vps)
3. [Hardening du serveur](#3-hardening-du-serveur-sécurité-de-base)
4. [Installation de Docker + Docker Compose](#4-installation-de-docker--docker-compose)
5. [Configuration DNS](#5-configuration-dns)
6. [Dockerfiles multi-stage](#6-dockerfiles-multi-stage)
7. [docker-compose.yml (développement local)](#7-docker-composeyml-développement-local)
8. [docker-compose.prod.yml (production)](#8-docker-composeprodyml-production)
9. [Traefik + Let's Encrypt](#9-traefik--lets-encrypt)
10. [Variables d'environnement](#10-variables-denvironnement)
11. [Migrations Drizzle](#11-migrations-drizzle)
12. [Premier déploiement manuel](#12-premier-déploiement-manuel)
13. [CI/CD GitHub Actions](#13-cicd-github-actions)
14. [Backups automatisés](#14-backups-automatisés)
15. [Monitoring & logs](#15-monitoring--logs)
16. [Procédures opérationnelles](#16-procédures-opérationnelles)
17. [Checklist finale](#17-checklist-de-mise-en-production)

---

## 1. Choix du VPS Hostinger pour le MVP

### Plans Hostinger (référence)

| Plan | vCPU | RAM | NVMe | Bande passante | Prix promo / renouvellement |
|---|---|---|---|---|---|
| KVM 1 | 1 | 4 GB | 50 GB | 4 TB | 6,49 $ / 11,99 $ |
| KVM 2 | 2 | 8 GB | 100 GB | 8 TB | 8,99 $ / 14,99 $ |
| **KVM 4** ⭐ | **4** | **16 GB** | **200 GB** | **16 TB** | **12,99 $ / 28,99 $** |
| KVM 8 | 8 | 32 GB | 400 GB | 32 TB | 25,99 $ / 49,99 $ |

### Recommandation MVP : **KVM 4**

| Charge | Estimation RAM |
|---|---|
| Frontend Nginx | ~50 MB |
| API NestJS | ~400 MB |
| PostgreSQL + pgvector | ~800 MB (incl. cache 200 MB) |
| Redis | ~250 MB |
| Worker WhatsApp Baileys (×3 sessions) | ~600 MB |
| Worker Publisher | ~200 MB |
| Worker Higgsfield Polling | ~150 MB |
| Traefik | ~100 MB |
| Tampon OS + cache disque | ~2 GB |
| **Total estimé** | **~4,5 GB** |

Le **KVM 4 (16 GB RAM)** te donne :
- Une marge **3x** pour faire face aux pics (génération vidéo, broadcast WhatsApp)
- La capacité d'héberger 5-10 sessions WhatsApp simultanées
- 200 GB disque : médias cache, backups, logs, DB jusqu'à ~10k workspaces actifs
- Possibilité de tester sans changer de plan pendant 6-12 mois

### Configuration commande Hostinger

- **OS** : Ubuntu 24.04 LTS (**plain OS**, pas Plesk/cPanel)
- **Localisation** : France (Lyon) ou Allemagne (Francfort) pour latence optimale Cameroun/Europe (~150-200 ms)
- **Période** : 24 mois si possible (prix promo verrouillé)
- **Nom d'hôte** : `adforge-prod-01.adforge.com`
- **SSH key** : ajouter ta clé publique dès la commande

---

## 2. Préparation initiale du VPS

### 2.1 Connexion SSH

```bash
# Depuis ton poste
ssh root@<IP-DU-VPS>
```

### 2.2 Mise à jour système

```bash
apt update && apt upgrade -y
apt install -y curl wget git ufw fail2ban htop ncdu unattended-upgrades \
  software-properties-common ca-certificates gnupg jq
```

### 2.3 Timezone

```bash
timedatectl set-timezone Africa/Douala   # ou Europe/Paris selon préférence ops
```

### 2.4 Utilisateur non-root

```bash
adduser adforge
usermod -aG sudo adforge
mkdir -p /home/adforge/.ssh
cp ~/.ssh/authorized_keys /home/adforge/.ssh/
chown -R adforge:adforge /home/adforge/.ssh
chmod 700 /home/adforge/.ssh
chmod 600 /home/adforge/.ssh/authorized_keys
```

Désormais tout passe par `ssh adforge@<IP>`.

### 2.5 Mises à jour de sécurité automatiques

```bash
dpkg-reconfigure -plow unattended-upgrades
```

---

## 3. Hardening du serveur (sécurité de base)

### 3.1 Désactiver le login root + auth par mot de passe

```bash
sudo nano /etc/ssh/sshd_config
```

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
Port 2222
MaxAuthTries 3
ClientAliveInterval 300
```

```bash
sudo systemctl restart ssh
```

⚠️ **Avant** de fermer ta session courante, ouvre une 2e session sur le port 2222 pour valider que tu peux te reconnecter.

### 3.2 Firewall UFW

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp        # SSH
sudo ufw allow 80/tcp          # HTTP → redirect HTTPS
sudo ufw allow 443/tcp         # HTTPS
sudo ufw enable
sudo ufw status verbose
```

### 3.3 Fail2ban

```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

```ini
[sshd]
enabled = true
port = 2222
maxretry = 3
findtime = 600
bantime = 3600
```

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

### 3.4 Sysctl hardening

```bash
sudo nano /etc/sysctl.d/99-adforge.conf
```

```
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.conf.all.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
fs.inotify.max_user_watches = 524288
vm.overcommit_memory = 1
```

```bash
sudo sysctl -p /etc/sysctl.d/99-adforge.conf
```

---

## 4. Installation de Docker + Docker Compose

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker adforge
newgrp docker

docker version
docker compose version
sudo systemctl enable docker
```

---

## 5. Configuration DNS

Chez ton registrar (Hostinger, Cloudflare, Namecheap…) :

| Type | Nom | Valeur | TTL |
|---|---|---|---|
| A | `adforge.com` | IP_DU_VPS | 300 |
| A | `www` | IP_DU_VPS | 300 |
| A | `api` | IP_DU_VPS | 300 |
| A | `traefik` | IP_DU_VPS | 300 |
| MX | `@` | (selon ton provider email) | 3600 |
| TXT | `@` | (SPF, ex: `v=spf1 include:spf.brevo.com -all`) | 3600 |

> **Conseil** : place Cloudflare devant en mode "Proxied" pour DDoS protection. **Désactive** le proxy sur `api.adforge.com` pour les webhooks (Stripe et Meta sont sensibles aux modifications de headers).

---

## 6. Dockerfiles multi-stage

### 6.1 `infra/docker/web.Dockerfile`

```dockerfile
# ─── Stage 1: Build ────────────────────────────────────────────────────────
FROM node:20-alpine AS builder
RUN corepack enable && corepack prepare pnpm@9 --activate
WORKDIR /app

COPY pnpm-workspace.yaml pnpm-lock.yaml package.json turbo.json ./
COPY packages packages
COPY apps/web/package.json apps/web/

RUN pnpm install --frozen-lockfile --filter @adforge/web...

COPY apps/web apps/web
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN pnpm --filter @adforge/web build

# ─── Stage 2: Runtime (Nginx) ──────────────────────────────────────────────
FROM nginx:1.27-alpine AS runtime
COPY infra/nginx/web.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/apps/web/dist /usr/share/nginx/html
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s CMD wget -q -O - http://localhost/healthz || exit 1
CMD ["nginx", "-g", "daemon off;"]
```

### 6.2 `infra/nginx/web.conf`

```nginx
server {
  listen 80;
  server_name _;

  root /usr/share/nginx/html;
  index index.html;

  gzip on;
  gzip_vary on;
  gzip_min_length 1024;
  gzip_types text/plain text/css text/xml application/json application/javascript application/xml+rss image/svg+xml;

  # Cache static assets longtemps (Vite met un hash dans le nom)
  location /assets/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
  }

  # SPA fallback
  location / {
    try_files $uri $uri/ /index.html;
  }

  location = /healthz {
    access_log off;
    return 200 'ok';
    add_header Content-Type text/plain;
  }

  add_header X-Frame-Options "SAMEORIGIN" always;
  add_header X-Content-Type-Options "nosniff" always;
  add_header Referrer-Policy "strict-origin-when-cross-origin" always;
  add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
}
```

### 6.3 `infra/docker/api.Dockerfile`

```dockerfile
FROM node:20-alpine AS builder
RUN corepack enable && corepack prepare pnpm@9 --activate
WORKDIR /app

COPY pnpm-workspace.yaml pnpm-lock.yaml package.json turbo.json ./
COPY packages packages
COPY apps/api/package.json apps/api/

RUN pnpm install --frozen-lockfile --filter @adforge/api...

COPY apps/api apps/api
RUN pnpm --filter @adforge/api build

# ─── Runtime ───────────────────────────────────────────────────────────────
FROM node:20-alpine AS runtime
RUN corepack enable && corepack prepare pnpm@9 --activate
WORKDIR /app

ENV NODE_ENV=production

COPY --from=builder /app/pnpm-workspace.yaml /app/pnpm-lock.yaml /app/package.json ./
COPY --from=builder /app/packages packages
COPY --from=builder /app/apps/api/package.json apps/api/
COPY --from=builder /app/apps/api/dist apps/api/dist
COPY --from=builder /app/apps/api/node_modules apps/api/node_modules
COPY --from=builder /app/node_modules node_modules

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -q -O - http://localhost:3000/healthz || exit 1

CMD ["node", "apps/api/dist/main.js"]
```

### 6.4 `infra/docker/worker.Dockerfile`

```dockerfile
FROM node:20-alpine AS builder
RUN apk add --no-cache python3 make g++ git    # pour native deps Baileys
RUN corepack enable && corepack prepare pnpm@9 --activate
WORKDIR /app

ARG WORKER_NAME           # worker-whatsapp | worker-publisher | worker-higgsfield

COPY pnpm-workspace.yaml pnpm-lock.yaml package.json turbo.json ./
COPY packages packages
COPY apps/${WORKER_NAME}/package.json apps/${WORKER_NAME}/

RUN pnpm install --frozen-lockfile --filter @adforge/${WORKER_NAME}...

COPY apps/${WORKER_NAME} apps/${WORKER_NAME}
RUN pnpm --filter @adforge/${WORKER_NAME} build

# ─── Runtime ───────────────────────────────────────────────────────────────
FROM node:20-alpine AS runtime
RUN corepack enable && corepack prepare pnpm@9 --activate
WORKDIR /app

ARG WORKER_NAME
ENV WORKER_NAME=${WORKER_NAME}
ENV NODE_ENV=production

COPY --from=builder /app/pnpm-workspace.yaml /app/pnpm-lock.yaml /app/package.json ./
COPY --from=builder /app/packages packages
COPY --from=builder /app/apps/${WORKER_NAME}/package.json apps/${WORKER_NAME}/
COPY --from=builder /app/apps/${WORKER_NAME}/dist apps/${WORKER_NAME}/dist
COPY --from=builder /app/apps/${WORKER_NAME}/node_modules apps/${WORKER_NAME}/node_modules
COPY --from=builder /app/node_modules node_modules

EXPOSE 3001
HEALTHCHECK --interval=30s --timeout=3s CMD wget -q -O - http://localhost:3001/healthz || exit 1

CMD node apps/${WORKER_NAME}/dist/main.js
```

### 6.5 `infra/docker/migrator.Dockerfile` (migrations Drizzle one-shot)

```dockerfile
FROM node:20-alpine
RUN corepack enable && corepack prepare pnpm@9 --activate
WORKDIR /app

COPY pnpm-workspace.yaml pnpm-lock.yaml package.json turbo.json ./
COPY packages packages

RUN pnpm install --frozen-lockfile --filter @adforge/db...

WORKDIR /app/packages/db
CMD ["pnpm", "migrate"]
```

---

## 7. docker-compose.yml (développement local)

```yaml
# infra/docker-compose.yml — dev local
name: adforge-dev

networks:
  internal:
    driver: bridge

volumes:
  postgres_data_dev:
  redis_data_dev:
  whatsapp_auth_dev:

services:
  postgres:
    image: pgvector/pgvector:pg16
    restart: unless-stopped
    environment:
      POSTGRES_DB: adforge
      POSTGRES_USER: adforge
      POSTGRES_PASSWORD: dev_password_change_me
    ports:
      - "5432:5432"   # exposé en local pour Drizzle Studio depuis le host
    volumes:
      - postgres_data_dev:/var/lib/postgresql/data
    networks: [internal]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U adforge"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --requirepass dev_redis_password --appendonly yes
    ports:
      - "6379:6379"
    volumes:
      - redis_data_dev:/data
    networks: [internal]

  # Mailhog pour tester les emails en dev sans envoyer
  mailhog:
    image: mailhog/mailhog:latest
    restart: unless-stopped
    ports:
      - "1025:1025"   # SMTP
      - "8025:8025"   # Web UI
    networks: [internal]
```

### Commandes courantes en dev

```bash
# Démarrer la stack dev (DB + Redis + Mailhog)
docker compose -f infra/docker-compose.yml up -d

# Démarrer les apps en mode dev (depuis le host, hors Docker)
pnpm dev                # turbo run dev → web + api + workers en parallèle

# Drizzle Studio (interface web pour la DB)
pnpm --filter @adforge/db studio       # http://localhost:4983

# Mailhog UI
open http://localhost:8025
```

---

## 8. docker-compose.prod.yml (production)

```yaml
# infra/docker-compose.prod.yml
name: adforge-prod

networks:
  edge:
    driver: bridge
  internal:
    driver: bridge

volumes:
  postgres_data:
  redis_data:
  traefik_letsencrypt:
  whatsapp_auth:

x-logging: &default-logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "5"
    compress: "true"

services:
  # ─── Reverse Proxy + TLS ─────────────────────────────────────────────────
  traefik:
    image: traefik:v3.1
    restart: unless-stopped
    command:
      - --providers.docker=true
      - --providers.docker.exposedByDefault=false
      - --providers.docker.network=adforge-prod_edge
      - --entrypoints.web.address=:80
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.web.http.redirections.entrypoint.scheme=https
      - --entrypoints.websecure.address=:443
      - --certificatesresolvers.letsencrypt.acme.email=${ADMIN_EMAIL}
      - --certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json
      - --certificatesresolvers.letsencrypt.acme.tlschallenge=true
      - --api.dashboard=true
      - --log.level=INFO
      - --accesslog=true
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik_letsencrypt:/letsencrypt
    networks: [edge]
    logging: *default-logging
    labels:
      - traefik.enable=true
      - traefik.http.routers.dashboard.rule=Host(`traefik.${DOMAIN}`)
      - traefik.http.routers.dashboard.entrypoints=websecure
      - traefik.http.routers.dashboard.tls.certresolver=letsencrypt
      - traefik.http.routers.dashboard.service=api@internal
      - traefik.http.routers.dashboard.middlewares=auth
      - traefik.http.middlewares.auth.basicauth.users=${TRAEFIK_BASIC_AUTH}

  # ─── PostgreSQL avec pgvector ────────────────────────────────────────────
  postgres:
    image: pgvector/pgvector:pg16
    restart: unless-stopped
    environment:
      POSTGRES_DB: adforge
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks: [internal]
    logging: *default-logging
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          memory: 2G

  # ─── Redis ──────────────────────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: >
      redis-server
      --requirepass ${REDIS_PASSWORD}
      --maxmemory 512mb
      --maxmemory-policy allkeys-lru
      --appendonly yes
    volumes:
      - redis_data:/data
    networks: [internal]
    logging: *default-logging
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s

  # ─── Migrator (one-shot Drizzle) ────────────────────────────────────────
  migrator:
    image: ghcr.io/${GITHUB_REPO}/migrator:${IMAGE_TAG:-latest}
    depends_on:
      postgres: { condition: service_healthy }
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/adforge
    networks: [internal]
    restart: "no"        # job one-shot, ne pas relancer en boucle

  # ─── Frontend Web ───────────────────────────────────────────────────────
  web:
    image: ghcr.io/${GITHUB_REPO}/web:${IMAGE_TAG:-latest}
    restart: unless-stopped
    networks: [edge]
    logging: *default-logging
    labels:
      - traefik.enable=true
      - traefik.docker.network=adforge-prod_edge
      - traefik.http.routers.web.rule=Host(`${DOMAIN}`) || Host(`www.${DOMAIN}`)
      - traefik.http.routers.web.entrypoints=websecure
      - traefik.http.routers.web.tls.certresolver=letsencrypt
      - traefik.http.services.web.loadbalancer.server.port=80
      - traefik.http.middlewares.www-redirect.redirectregex.regex=^https://www\.(.+)
      - traefik.http.middlewares.www-redirect.redirectregex.replacement=https://$$1
      - traefik.http.routers.web.middlewares=www-redirect

  # ─── API NestJS ─────────────────────────────────────────────────────────
  api:
    image: ghcr.io/${GITHUB_REPO}/api:${IMAGE_TAG:-latest}
    restart: unless-stopped
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
      migrator: { condition: service_completed_successfully }
    env_file: [./.env.prod]
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/adforge
      REDIS_URL: redis://:${REDIS_PASSWORD}@redis:6379
    networks: [edge, internal]
    logging: *default-logging
    labels:
      - traefik.enable=true
      - traefik.docker.network=adforge-prod_edge
      - traefik.http.routers.api.rule=Host(`api.${DOMAIN}`)
      - traefik.http.routers.api.entrypoints=websecure
      - traefik.http.routers.api.tls.certresolver=letsencrypt
      - traefik.http.services.api.loadbalancer.server.port=3000
      - traefik.http.middlewares.api-ratelimit.ratelimit.average=100
      - traefik.http.middlewares.api-ratelimit.ratelimit.burst=200
      - traefik.http.routers.api.middlewares=api-ratelimit

  # ─── Worker WhatsApp ────────────────────────────────────────────────────
  worker-whatsapp:
    image: ghcr.io/${GITHUB_REPO}/worker-whatsapp:${IMAGE_TAG:-latest}
    restart: unless-stopped
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
      migrator: { condition: service_completed_successfully }
    env_file: [./.env.prod]
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/adforge
      REDIS_URL: redis://:${REDIS_PASSWORD}@redis:6379
    volumes:
      - whatsapp_auth:/app/auth_sessions
    networks: [internal]
    logging: *default-logging
    deploy:
      resources:
        limits:
          memory: 1G

  # ─── Worker Publisher ───────────────────────────────────────────────────
  worker-publisher:
    image: ghcr.io/${GITHUB_REPO}/worker-publisher:${IMAGE_TAG:-latest}
    restart: unless-stopped
    depends_on:
      redis: { condition: service_healthy }
      migrator: { condition: service_completed_successfully }
    env_file: [./.env.prod]
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/adforge
      REDIS_URL: redis://:${REDIS_PASSWORD}@redis:6379
    networks: [internal]
    logging: *default-logging

  # ─── Worker Higgsfield ──────────────────────────────────────────────────
  worker-higgsfield:
    image: ghcr.io/${GITHUB_REPO}/worker-higgsfield:${IMAGE_TAG:-latest}
    restart: unless-stopped
    depends_on:
      redis: { condition: service_healthy }
      migrator: { condition: service_completed_successfully }
    env_file: [./.env.prod]
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/adforge
      REDIS_URL: redis://:${REDIS_PASSWORD}@redis:6379
    networks: [internal]
    logging: *default-logging
```

---

## 9. Traefik + Let's Encrypt

Le `docker-compose.prod.yml` configure tout. Points clés :

- **Dashboard Traefik** accessible sur `https://traefik.adforge.com` protégé par Basic Auth
- **HTTPS forcé** : tout HTTP redirigé vers HTTPS
- **Cert auto-renewal** : ACME via TLS challenge (port 443), renouvelé tous les 60 jours
- **acme.json** stocké dans le volume `traefik_letsencrypt`

### Générer le basic auth Traefik

```bash
sudo apt install -y apache2-utils
htpasswd -nb admin 'MotDePasseFort!' | sed -e 's/\$/\$\$/g'
# Copier la sortie dans TRAEFIK_BASIC_AUTH du .env.prod (les $$ sont nécessaires pour docker-compose)
```

---

## 10. Variables d'environnement

### `.env.prod` (à créer sur le VPS, **jamais commité**)

```bash
# ═══════════════════════════════════════════════════════════════════════
# DEPLOYMENT
# ═══════════════════════════════════════════════════════════════════════
DOMAIN=adforge.com
ADMIN_EMAIL=admin@adforge.com
GITHUB_REPO=tonpseudo/adforge
IMAGE_TAG=latest
TRAEFIK_BASIC_AUTH=admin:$$2y$$05$$...

# ═══════════════════════════════════════════════════════════════════════
# DATABASE (PostgreSQL dockerisé local)
# ═══════════════════════════════════════════════════════════════════════
POSTGRES_USER=adforge
POSTGRES_PASSWORD=<32-char-strong>
REDIS_PASSWORD=<32-char-strong>

# ═══════════════════════════════════════════════════════════════════════
# AUTH
# ═══════════════════════════════════════════════════════════════════════
JWT_ACCESS_SECRET=<64-char-random>
JWT_REFRESH_SECRET=<64-char-random>
JWT_ACCESS_TTL=15m
JWT_REFRESH_TTL=30d
COOKIE_DOMAIN=.adforge.com

# Chiffrement des tokens OAuth en base
TOKEN_ENCRYPTION_KEY=<base64 32 bytes>

# ═══════════════════════════════════════════════════════════════════════
# APIs EXTERNES
# ═══════════════════════════════════════════════════════════════════════
HIGGSFIELD_API_KEY=hf_xxx
HIGGSFIELD_BASE_URL=https://api.higgsfield.ai/v1
OPENROUTER_API_KEY=sk-or-xxx
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
OPENAI_API_KEY=sk-xxx                  # Whisper + TTS
ELEVENLABS_API_KEY=                    # Optionnel premium

META_APP_ID=xxx
META_APP_SECRET=xxx
META_WEBHOOK_VERIFY_TOKEN=xxx
META_GRAPH_VERSION=v21.0
META_REDIRECT_URI=https://api.adforge.com/oauth/meta/callback

TIKTOK_CLIENT_KEY=xxx
TIKTOK_CLIENT_SECRET=xxx
TIKTOK_REDIRECT_URI=https://api.adforge.com/oauth/tiktok/callback

# ═══════════════════════════════════════════════════════════════════════
# PAIEMENTS
# ═══════════════════════════════════════════════════════════════════════
STRIPE_SECRET_KEY=sk_live_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

CINETPAY_API_KEY=xxx
CINETPAY_SITE_ID=xxx
CINETPAY_SECRET_KEY=xxx
CINETPAY_NOTIFY_URL=https://api.adforge.com/webhooks/cinetpay
CINETPAY_RETURN_URL=https://adforge.com/billing/success

# ═══════════════════════════════════════════════════════════════════════
# STORAGE (Cloudflare R2)
# ═══════════════════════════════════════════════════════════════════════
R2_ACCOUNT_ID=xxx
R2_ACCESS_KEY_ID=xxx
R2_SECRET_ACCESS_KEY=xxx
R2_BUCKET=adforge-media
R2_PUBLIC_URL=https://cdn.adforge.com

# ═══════════════════════════════════════════════════════════════════════
# EMAIL (Nodemailer SMTP)
# ═══════════════════════════════════════════════════════════════════════
SMTP_HOST=smtp-relay.brevo.com
SMTP_PORT=587
SMTP_USER=xxx
SMTP_PASS=xxx
SMTP_FROM=AdForge <no-reply@adforge.com>

# ═══════════════════════════════════════════════════════════════════════
# OBSERVABILITÉ
# ═══════════════════════════════════════════════════════════════════════
SENTRY_DSN=https://xxx@sentry.io/xxx
LOG_LEVEL=info
NODE_ENV=production
```

### Génération de secrets sûrs

```bash
# 32 caractères pour DB / Redis
openssl rand -base64 32

# 64 caractères pour JWT secrets
openssl rand -hex 64

# Clé de chiffrement 32 bytes pour AES-256
openssl rand -base64 32
```

### Protection du fichier

```bash
chmod 600 /home/adforge/adforge/infra/.env.prod
chown adforge:adforge /home/adforge/adforge/infra/.env.prod
```

---

## 11. Migrations Drizzle

### 11.1 Workflow de développement

```bash
# 1. Modifier le schema dans packages/db/src/schema.ts

# 2. Générer la migration
pnpm --filter @adforge/db generate
# → crée packages/db/drizzle/0001_xxxxx.sql

# 3. Inspecter le SQL généré, l'éditer si nécessaire

# 4. Appliquer en local
pnpm --filter @adforge/db migrate

# 5. Commit le SQL + le snapshot drizzle.json
git add packages/db/drizzle/
git commit -m "feat(db): add whatsapp_messages table"
```

### 11.2 Workflow de production

Les migrations sont appliquées par le service `migrator` du `docker-compose.prod.yml`. Il s'exécute **une seule fois** avant que l'API et les workers démarrent.

```yaml
migrator:
  image: ghcr.io/${GITHUB_REPO}/migrator:${IMAGE_TAG}
  restart: "no"
api:
  depends_on:
    migrator: { condition: service_completed_successfully }
```

### 11.3 Rollback

Drizzle ne gère pas de rollback automatique. Stratégie :
- **Toujours rétro-compatible** : ajouter avant supprimer, en 2 déploiements minimum
- **Backup avant chaque migration majeure** (script de backup automatique avant déploiement, cf. § 14)
- En cas d'urgence, **restaurer le snapshot PostgreSQL** + redéployer l'image précédente

### 11.4 Drizzle Studio

```bash
# En dev local
pnpm --filter @adforge/db studio
# → http://localhost:4983

# En prod (via tunnel SSH)
ssh -L 4983:localhost:4983 adforge@<IP-VPS> -p 2222
# puis sur le VPS
docker compose exec api node -e "..."  # accès direct via psql plutôt :
docker compose exec postgres psql -U adforge adforge
```

---

## 12. Premier déploiement manuel

### 12.1 Cloner le repo sur le VPS

```bash
ssh adforge@<IP> -p 2222
mkdir -p ~/adforge && cd ~/adforge
git clone git@github.com:tonpseudo/adforge.git .   # SSH key needed
```

### 12.2 Authentifier Docker au GHCR

```bash
echo $GHCR_TOKEN | docker login ghcr.io -u tonpseudo --password-stdin
```

(`GHCR_TOKEN` = personal access token avec scope `read:packages`)

### 12.3 Construire/pousser les images (depuis ton poste de dev)

```bash
# Sur ton poste local
docker buildx create --use --name adforge-builder

# Web
docker buildx build \
  -f infra/docker/web.Dockerfile \
  --build-arg VITE_API_URL=https://api.adforge.com \
  --platform linux/amd64 \
  -t ghcr.io/tonpseudo/adforge/web:latest \
  --push .

# API
docker buildx build \
  -f infra/docker/api.Dockerfile \
  --platform linux/amd64 \
  -t ghcr.io/tonpseudo/adforge/api:latest \
  --push .

# Migrator
docker buildx build \
  -f infra/docker/migrator.Dockerfile \
  --platform linux/amd64 \
  -t ghcr.io/tonpseudo/adforge/migrator:latest \
  --push .

# Workers
for w in worker-whatsapp worker-publisher worker-higgsfield; do
  docker buildx build \
    -f infra/docker/worker.Dockerfile \
    --build-arg WORKER_NAME=$w \
    --platform linux/amd64 \
    -t ghcr.io/tonpseudo/adforge/$w:latest \
    --push .
done
```

### 12.4 Démarrer la stack

```bash
# Sur le VPS
cd ~/adforge/infra
docker compose -f docker-compose.prod.yml --env-file .env.prod pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
docker compose -f docker-compose.prod.yml ps
```

### 12.5 Seed initial (super admin + plans par défaut)

```bash
docker compose -f docker-compose.prod.yml exec api node apps/api/dist/seed.js
```

Le script `seed.ts` crée :
- 1 super admin avec mot de passe à changer
- Les 4 plans (Free, Starter, Pro, Business)
- Les coûts Higgsfield par défaut

### 12.6 Vérification

```bash
# Logs
docker compose -f docker-compose.prod.yml logs -f api

# Health
curl https://api.adforge.com/healthz
curl https://adforge.com/healthz

# Cert Let's Encrypt
echo | openssl s_client -connect adforge.com:443 -servername adforge.com 2>/dev/null \
  | openssl x509 -noout -dates
```

---

## 13. CI/CD GitHub Actions

### 13.1 `.github/workflows/ci.yml` — tests sur PR

```yaml
name: CI

on:
  push: { branches: [main] }
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: pgvector/pgvector:pg16
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_USER: test
          POSTGRES_DB: test
        ports: ['5432:5432']
        options: >-
          --health-cmd "pg_isready -U test"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm --filter @adforge/db generate    # vérifie pas de drift
      - env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test
        run: pnpm --filter @adforge/db migrate
      - run: pnpm turbo lint typecheck test
```

### 13.2 `.github/workflows/deploy.yml` — build & deploy sur push `main`

```yaml
name: Deploy

on:
  push: { branches: [main] }
  workflow_dispatch:

env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ${{ github.repository }}

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        target:
          - { name: web, dockerfile: infra/docker/web.Dockerfile, build_args: "VITE_API_URL=https://api.adforge.com" }
          - { name: api, dockerfile: infra/docker/api.Dockerfile }
          - { name: migrator, dockerfile: infra/docker/migrator.Dockerfile }
          - { name: worker-whatsapp, dockerfile: infra/docker/worker.Dockerfile, build_args: "WORKER_NAME=worker-whatsapp" }
          - { name: worker-publisher, dockerfile: infra/docker/worker.Dockerfile, build_args: "WORKER_NAME=worker-publisher" }
          - { name: worker-higgsfield, dockerfile: infra/docker/worker.Dockerfile, build_args: "WORKER_NAME=worker-higgsfield" }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/metadata-action@v5
        id: meta
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/${{ matrix.target.name }}
          tags: |
            type=raw,value=latest
            type=sha,prefix=sha-
            type=ref,event=branch
      - uses: docker/build-push-action@v6
        with:
          context: .
          file: ${{ matrix.target.dockerfile }}
          push: true
          platforms: linux/amd64
          build-args: ${{ matrix.target.build_args }}
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.VPS_HOST }}
          username: adforge
          key: ${{ secrets.VPS_SSH_KEY }}
          port: 2222
          script: |
            set -euo pipefail
            cd ~/adforge
            git pull --ff-only origin main
            cd infra
            # Backup DB avant déploiement
            ~/scripts/backup-postgres.sh
            # Pull + up
            docker compose -f docker-compose.prod.yml --env-file .env.prod pull
            docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
            # Cleanup vieilles images
            docker image prune -af --filter "until=24h"
```

### 13.3 Secrets GitHub à configurer

| Nom | Valeur |
|---|---|
| `VPS_HOST` | IP du VPS |
| `VPS_SSH_KEY` | Clé privée SSH (générer une key dédiée CI/CD) |

`GITHUB_TOKEN` est auto-généré.

---

## 14. Backups automatisés

### 14.1 Script de backup PostgreSQL

```bash
# /home/adforge/scripts/backup-postgres.sh
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR="/home/adforge/backups/postgres"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
KEEP_DAYS=14

mkdir -p "$BACKUP_DIR"

cd /home/adforge/adforge/infra
docker compose -f docker-compose.prod.yml --env-file .env.prod \
  exec -T postgres pg_dump -U adforge --clean --if-exists adforge \
  | gzip > "$BACKUP_DIR/adforge_${TIMESTAMP}.sql.gz"

# Upload R2 (optionnel mais recommandé)
if [ -n "${R2_BACKUP_BUCKET:-}" ]; then
  aws s3 cp "$BACKUP_DIR/adforge_${TIMESTAMP}.sql.gz" \
    "s3://${R2_BACKUP_BUCKET}/postgres/" \
    --endpoint-url "https://${R2_ACCOUNT_ID}.r2.cloudflarestorage.com"
fi

# Rotation locale
find "$BACKUP_DIR" -type f -name '*.sql.gz' -mtime +${KEEP_DAYS} -delete

echo "[$(date)] Backup OK: adforge_${TIMESTAMP}.sql.gz"
```

```bash
chmod +x /home/adforge/scripts/backup-postgres.sh
```

### 14.2 Crontab

```bash
crontab -e
```

```cron
# Backup PostgreSQL toutes les 6h
0 */6 * * * /home/adforge/scripts/backup-postgres.sh >> /home/adforge/logs/backup.log 2>&1

# Backup volumes Docker (sessions WhatsApp) hebdo
0 3 * * 0 /home/adforge/scripts/backup-volumes.sh >> /home/adforge/logs/backup.log 2>&1

# Health check + alerte
*/5 * * * * /home/adforge/scripts/healthcheck.sh
```

### 14.3 Restauration

```bash
# Stopper l'API et workers (laisser postgres tourner)
cd /home/adforge/adforge/infra
docker compose -f docker-compose.prod.yml stop api worker-whatsapp worker-publisher worker-higgsfield

# Restaurer
gunzip -c /home/adforge/backups/postgres/adforge_20260514_030000.sql.gz | \
  docker compose -f docker-compose.prod.yml exec -T postgres psql -U adforge adforge

# Redémarrer
docker compose -f docker-compose.prod.yml up -d
```

### 14.4 Hostinger weekly backups

Hostinger fournit des **backups hebdomadaires gratuits** au niveau VM. Combinés à tes backups DB toutes les 6h + snapshots manuels avant déploiements majeurs → RPO ~6h, RTO ~15-30 min.

---

## 15. Monitoring & logs

### 15.1 Logs Docker

```bash
# Logs temps réel
docker compose -f docker-compose.prod.yml logs -f --tail=100 api

# Logs 24h
docker compose -f docker-compose.prod.yml logs --since 24h api

# Filtrer un worker spécifique
docker compose -f docker-compose.prod.yml logs -f worker-whatsapp
```

Rotation configurée via `x-logging` dans le compose (max 10 MB × 5 fichiers compressés par service).

### 15.2 Sentry (erreurs)

Côté NestJS et React, intégrer `@sentry/node` et `@sentry/react`. Le DSN est dans `.env.prod`.

### 15.3 Uptime monitoring externe

Options gratuites :
- **UptimeRobot** (free, ping toutes les 5 min) : `adforge.com`, `api.adforge.com/healthz`
- **BetterStack** : meilleure UI, incident management
- **Self-hosted** : Uptime Kuma sur un sous-domaine

### 15.4 Métriques (phase 2)

Stack Prometheus + Grafana + node-exporter quand tu dépasses 100 workspaces actifs. Pas nécessaire pour le MVP.

---

## 16. Procédures opérationnelles

### Déployer manuellement

```bash
ssh adforge@<IP> -p 2222
cd ~/adforge/infra
docker compose -f docker-compose.prod.yml --env-file .env.prod pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
```

### Rollback rapide

```bash
export IMAGE_TAG=sha-abc1234   # SHA précédent
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
```

### Redémarrer un service

```bash
docker compose -f docker-compose.prod.yml restart api
```

### Shell dans un container

```bash
docker compose -f docker-compose.prod.yml exec api sh
```

### Lancer une migration Drizzle manuellement

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod \
  run --rm migrator
```

### Connexion psql

```bash
docker compose -f docker-compose.prod.yml exec postgres \
  psql -U adforge adforge
```

### Vider les jobs BullMQ bloqués

```bash
docker compose -f docker-compose.prod.yml exec redis \
  redis-cli -a "$REDIS_PASSWORD" --scan --pattern 'bull:*:stalled' | \
  xargs -I {} redis-cli -a "$REDIS_PASSWORD" del {}
```

### Mise à jour de l'OS

```bash
sudo apt update && sudo apt upgrade -y
sudo reboot   # à planifier pendant heures creuses
```

### Régénérer une session WhatsApp

```bash
docker compose -f docker-compose.prod.yml exec worker-whatsapp \
  node apps/worker-whatsapp/dist/cli.js qr --session-id <ID>
```

Le QR s'affiche en ASCII → scan via WhatsApp mobile.

---

## 17. Checklist de mise en production

- [ ] VPS Hostinger KVM 4 commandé, IP attribuée
- [ ] DNS configurés (A : `@`, `www`, `api`, `traefik`)
- [ ] SSH durci (port 2222, no root, no password)
- [ ] UFW activé (2222, 80, 443)
- [ ] Fail2ban actif
- [ ] Docker + Compose installés
- [ ] `.env.prod` rempli (chmod 600)
- [ ] Repo cloné dans `~/adforge`
- [ ] Images poussées sur GHCR (web, api, migrator, ×3 workers)
- [ ] `docker compose up -d` ok
- [ ] Service `migrator` terminé en succès (Drizzle migrations OK)
- [ ] Certificats Let's Encrypt délivrés (`adforge.com`, `api.adforge.com`, `traefik.adforge.com`)
- [ ] Seed initial (super admin + plans par défaut)
- [ ] Test smoke : login → workspace → produit → vidéo Higgsfield → publication
- [ ] Backups crontab actifs (PostgreSQL toutes les 6h)
- [ ] UptimeRobot configuré
- [ ] Sentry recevant les events
- [ ] GitHub Actions CI/CD vert
