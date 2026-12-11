# Déploiement en production (guide pour l'équipe technique)

> Rédigé le 2026-12-11, sur le modèle du guide de déploiement de LDS Connect.
> Faso Résultats ne dépend d'aucun fournisseur cloud : il suffit d'un serveur Linux
> avec Docker, **hébergé au Burkina Faso** (souveraineté des données, `CLAUDE.md`).
> Ce guide décrit une installation sur **un seul serveur**, adaptée au pilote.
> Pour un poste de développement, voir `docs/GUIDE_LOCAL.md`.

> ⚠️ **Prérequis non encore remplis dans le dépôt (voir `docs/AUDIT.md`).** Le
> `docker-compose.yml` actuel est un fichier de **développement**. Il recharge le code
> à chaque modification (`--reload`), monte le code source dans le conteneur, publie
> PostgreSQL sur le port 5432 et utilise le mot de passe `faso_secret`. Un fichier
> `docker-compose.prod.yml` doit être créé et testé avant la première mise en service
> (§ 2.3). Les points A1 à A4 de l'audit doivent aussi être corrigés.

---

## 1. Serveur

| Élément | Recommandation pilote |
|---|---|
| Système | Ubuntu Server 24.04 LTS ou Debian 12 |
| Processeur / mémoire | 4 vCPU, 8 Go de RAM (ex. VPS Premium IKA Cloud, 83 300 F/mois) |
| Disque | 80 Go SSD (base, fichiers importés, sauvegardes locales, journaux) |
| Réseau | IP publique fixe, ports 80 et 443 ouverts ; SSH limité aux administrateurs, par clé uniquement |
| Localisation | Burkina Faso (piste : IKA Cloud, datacenter Tier III Ouagadougou ; d'autres devis restent à comparer) |
| Accès | **accès root/SSH obligatoire** : à confirmer avec l'hébergeur avant de signer (« infogéré » peut le restreindre) |

Prévoir un second serveur plus petit (VPS Starter) pour la **recette**, avec sa
propre configuration et ses propres clés.

Installer Docker (paquet officiel `docker-ce` et plugin `docker compose`) et `git`.
Créer un utilisateur dédié (ex. `faso`), membre du groupe `docker`.

## 2. Installation

### 2.1 Récupérer le code

```bash
git clone <adresse-du-dépôt> /opt/faso-resultats && cd /opt/faso-resultats
```

### 2.2 Configuration (`backend/.env`)

Partir de `backend/.env.example`, puis renseigner :

| Variable | Valeur en production |
|---|---|
| `ENVIRONMENT` | `production` (refuse les secrets de développement au démarrage) |
| `CORS_ORIGINS` | `https://<domaine>` uniquement, jamais `localhost` ni `*` |
| `DATABASE_URL` | `postgresql+asyncpg://faso:<mot-de-passe-long>@db:5432/faso_resultats` |
| `JWT_SECRET_KEY` | 48 caractères aléatoires ou plus (`openssl rand -base64 48`) |
| `CANDIDAT_ENCRYPTION_KEY` | clé Fernet **neuve**, propre à la production (voir § 4.2) |
| `CANDIDAT_HASH_PEPPER` | chaîne aléatoire, propre à la production |
| `API_KEY_PEPPER` | chaîne aléatoire, distincte de la précédente |
| `RATE_LIMIT_PUBLIC` | `30/minute` (à réévaluer avant un jour de proclamation) |
| `CACHE_TTL_SECONDS` | `300` |

> **Contrôle au démarrage :** avec `ENVIRONMENT=production`, l'API **refuse de
> démarrer** si `JWT_SECRET_KEY`, `CANDIDAT_HASH_PEPPER` ou `API_KEY_PEPPER` gardent
> leur valeur de développement. Elle refuse aussi sans clé Fernet valide. Elle ne
> vérifie pas encore `CORS_ORIGINS` ni le mot de passe de la base : les relire à la
> main.

> **SMS :** l'envoi est un stub journalisé tant que le contrat Orange Business n'est
> pas signé (`docs/ROADMAP.md` § Phase 2). En production, le code OTP n'est pas
> renvoyé dans les réponses de l'API. Concrètement, **la connexion candidat par OTP
> ne fonctionne pas en production tant que le SMS n'est pas branché**. La
> consultation par numéro de PV, elle, fonctionne sans SMS.

### 2.3 Fichier `docker-compose.prod.yml` (à créer)

Changements à apporter par rapport au fichier de développement :

| Service | Développement (actuel) | Production |
|---|---|---|
| `db` | port 5432 publié, mot de passe `faso_secret` | **aucun port publié**, mot de passe lu depuis un fichier `.env` non versionné |
| `backend` | code monté en volume, `--reload`, port 8000 ouvert à tous | image construite sans montage du code, **plusieurs workers**, `--proxy-headers --forwarded-allow-ips=<IP du proxy>`, port lié à `127.0.0.1` |
| `frontend` | nginx sur le port 8080 | servi par le reverse proxy (§ 3), ou nginx lié à `127.0.0.1` |
| `redis` | déjà non publié | inchangé |

L'option `--proxy-headers` est **indispensable**. Sans elle, l'API voit toutes les
requêtes venir du reverse proxy. Tous les candidats du pays partageraient alors la
même limite de 30 requêtes par minute (audit, point A1).

### 2.4 Premier démarrage

```bash
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml exec backend alembic upgrade head
docker compose -f docker-compose.prod.yml exec backend python gerer_comptes.py \
  creer-super-admin <adresse-email> --nom "<Nom>"
```

> ⚠️ **Ne jamais lancer `seed.py` en production.** Il crée des comptes de démonstration
> avec le mot de passe public `ChangeMe123!`, et il ne refuse pas encore de s'exécuter
> quand `ENVIRONMENT=production` (audit, point A3). Les administrations clientes sont
> créées par le super-admin via l'API (`docs/GUIDE_LOCAL.md` § 6).

## 3. Reverse proxy et HTTPS

Le frontend appelle l'API **à la même adresse** dès qu'il n'est pas sur `localhost`
(`frontend/public/js/api.js`). Le reverse proxy doit donc servir les deux sous un
seul domaine :

- `/api/…` et `/health` → backend (`127.0.0.1:8000`) ;
- tout le reste → fichiers statiques de `frontend/public`.

Exemple avec **Caddy** (certificat HTTPS automatique), à adapter :

```
<domaine> {
    encode gzip
    handle /api/* {
        reverse_proxy 127.0.0.1:8000
    }
    handle /health {
        reverse_proxy 127.0.0.1:8000
    }
    handle {
        root * /opt/faso-resultats/frontend/public
        file_server
    }
    header {
        Strict-Transport-Security "max-age=31536000"
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "strict-origin-when-cross-origin"
    }
}
```

Une politique de sécurité du contenu (CSP) stricte suppose d'abord d'héberger
localement Tailwind et la police Poppins. Elles sont aujourd'hui chargées depuis des
CDN (audit, point M3).

## 4. Sauvegardes

### 4.1 Base de données

- **Chaque jour** : `pg_dump` compressé, conservé 14 jours sur le serveur (tâche cron).
- **Chaque semaine** : une copie **hors du serveur**, sur un second hébergeur au
  Burkina ou un support chiffré conservé par deux personnes habilitées.
- **Chaque mois** : un test de restauration sur le serveur de recette. Une sauvegarde
  jamais restaurée n'est pas une sauvegarde.

Sauvegarder aussi le volume `uploads_data`. Il contient les fichiers sources importés,
nécessaires à la traçabilité (chaque résultat doit pouvoir être remonté à son fichier).
Ces fichiers sont **en clair** sur le disque (`docs/CIL.md` § 7.2) : leurs copies
doivent être chiffrées.

### 4.2 Clés et secrets

Garder une copie de `backend/.env` **hors du serveur** : gestionnaire de mots de passe,
deux personnes habilitées.

**Perdre `CANDIDAT_ENCRYPTION_KEY` rend définitivement illisibles** les CNIB, dates
et lieux de naissance, ainsi que les profils candidats, même avec une sauvegarde de
la base. Il n'existe pas de procédure de rotation de cette clé à ce jour.

## 5. Mise à jour

```bash
cd /opt/faso-resultats
git pull
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml exec backend alembic upgrade head
```

- Sauvegarder la base **juste avant** chaque mise à jour.
- Ne jamais mettre à jour un jour de proclamation, ni la veille.
- Passer d'abord la mise à jour sur le serveur de recette.

## 6. Tâches planifiées

| Tâche | Fréquence | Commande |
|---|---|---|
| Purge des données candidats (CIL) | chaque nuit | `docker compose -f docker-compose.prod.yml exec -T backend python purge_candidats.py` |
| Sauvegarde de la base | chaque nuit | `pg_dump` (§ 4.1) |
| Copie hors serveur | chaque semaine | selon le support retenu |

## 7. Surveillance

- `GET /health` interrogé toutes les minutes par un service de supervision (celui de
  l'hébergeur, ou un outil externe), avec alerte par SMS ou courriel.
- Espace disque (imports et sauvegardes) et mémoire de Redis.
- Avant chaque jour de proclamation : **test de charge réel** sur cette
  infrastructure (k6 ou locust, `docs/ROADMAP.md` § Chantiers transverses), puis
  préchauffage du cache.

## 8. Jour de proclamation : liste de contrôle

1. Mise à jour gelée depuis au moins 48 h ; sauvegarde fraîche vérifiée.
2. Liste importée, prévisualisée et **validée par l'administration** (jamais publiée
   sans validation humaine).
3. Publication à l'heure convenue avec l'administration, pas avant.
4. Une personne de l'équipe surveille `/health`, les journaux et la charge pendant les
   premières heures.
5. Message prêt pour les réseaux sociaux de l'administration, avec le lien officiel.
