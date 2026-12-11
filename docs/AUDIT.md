# Audit de Faso Résultats — état consolidé

> Mis à jour le 2026-12-11. Ce document reprend les audits du 2026-08-17 et du
> 2026-09-28 (historique dans `CLAUDE.md`). Il ajoute les constats d'une comparaison
> avec l'audit de LDS Connect : les points de déploiement que ce projet avait déjà
> rencontrés.
> Gravité : **À corriger avant la mise en service** (A), **Haute** (H, avant ouverture
> au public), **Moyenne** (M, dans les premières semaines), **Basse** (B, finition).
> Chaque constat nouveau a été vérifié dans le code le 2026-12-11.

---

## 1. Points ouverts

### À corriger avant la mise en service

| # | Constat | Conséquence | Correction proposée |
|---|---|---|---|
| A1 | **IP des visiteurs perdue derrière le reverse proxy** : la limite de débit utilise `get_remote_address` (`app/core/rate_limit.py`), et uvicorn n'est pas lancé avec `--proxy-headers` | En production, toutes les requêtes semblent venir du proxy : **le pays entier partage 30 requêtes/minute**, la consultation devient inutilisable le jour de la proclamation | Lancer uvicorn avec `--proxy-headers --forwarded-allow-ips=<IP du proxy>` ; ajouter un test (`docs/DEPLOIEMENT.md` § 2.3) |
| A2 | **Pas de configuration Docker de production** : `docker-compose.yml` utilise `--reload`, monte le code, publie PostgreSQL (5432) avec le mot de passe `faso_secret` | Base exposée sur Internet avec un mot de passe public si le fichier est utilisé tel quel | Créer et tester `docker-compose.prod.yml` (`docs/DEPLOIEMENT.md` § 2.3) |
| A3 | **`seed.py` s'exécute en production** et crée des comptes avec le mot de passe public `ChangeMe123!` | Prise de contrôle de l'espace administration si le seed est lancé par erreur | Refuser l'exécution quand `ENVIRONMENT=production` (même garde-fou que LDS Connect) |
| A4 | **Pages légales absentes** : le formulaire candidat renvoie à « notre politique de confidentialité », qui n'existe pas ; il n'y a ni mentions légales ni conditions d'utilisation | Consentement CIL mal informé ; manque visible lors d'une audience | Textes rédigés dans `docs/legal/` (à faire valider), puis à publier sur le site avec des liens en pied de page |

### Haute

| # | Constat | Correction proposée |
|---|---|---|
| H1 | Documentation interactive de l'API (`/docs`, `/openapi.json`) ouverte en production | La fermer quand `ENVIRONMENT=production` (garder une option pour la recette) |
| H2 | Aucun en-tête de sécurité (HSTS, `X-Frame-Options`, `nosniff`…) | Les ajouter au reverse proxy (exemple Caddy dans `docs/DEPLOIEMENT.md` § 3) |
| H3 | Connexion candidat par OTP impossible en production tant que le SMS n'est pas branché | Documenté ; ne pas promettre l'espace candidat avant le contrat Orange Business |

### Moyenne

| # | Constat | Correction proposée |
|---|---|---|
| M1 | Pas de double authentification pour les comptes d'administration | TOTP obligatoire pour super-admin et admin d'administration |
| M2 | Sauvegardes manuelles uniquement (`pg_dump` dans `docs/GUIDE_LOCAL.md`), ni planifiées, ni chiffrées, ni testées | Tâche planifiée et copie hors serveur (`docs/DEPLOIEMENT.md` § 4) |
| M3 | Tailwind (CDN de développement) et Poppins chargés depuis des serveurs étrangers | Les héberger localement : performance en 3G, CSP possible, pas de dépendance externe |
| M4 | Session candidat valable 30 jours sans révocation possible | Liste de révocation ou durée plus courte avec renouvellement |
| M5 | Écart de comptage OCR (`erreurs_fichier`) non bloquant à la publication | Le rendre bloquant, ou exiger une confirmation explicite |
| M6 | Aucune purge de la table `resultats` | Durée de conservation à fixer avec la CIL et les administrations |
| M7 | Fichiers sources importés en clair sur le disque | Chiffrement au repos ou purge après publication (`docs/CIL.md` § 7.2) |
| M8 | `CORS_ORIGINS` non vérifié au démarrage en production (`localhost` ou `*` acceptés) | L'ajouter à `_valider_secrets_production` |
| M9 | Notifications abandonnées en heure silencieuse (22 h–6 h) au lieu d'être reportées | À traiter avec la file RQ de la Phase 2 |

### Basse

| # | Constat | Correction proposée |
|---|---|---|
| B1 | Deux domaines coexistent : `faso-resultats.bf` (seed, guide) et `fasoresultats.bf` (contact DPO, docs) | Choisir le domaine définitif, puis harmoniser |
| B2 | L'alias de colonne `"mention"` est importé dans `decision` sans contrôle métier | Avertissement à l'import |
| B3 | Pas de procédure de rotation de la clé de chiffrement | À documenter avant la deuxième année d'exploitation |
| B4 | Le `jury` n'est pas demandé au candidat à l'inscription (désambiguïsation par CNIB, date de naissance ou OTP) | À décider avec la première administration cliente |

## 2. Points corrigés (rappel)

| Date | Point |
|---|---|
| 2026-08-17 | « NON ADMIS » lu comme « ADMIS » dans les communiqués scannés |
| 2026-08-17 | Rapprochement candidat ↔ résultat sans filtre sur le jury |
| 2026-08-17 | Validation humaine non revalidée côté serveur |
| 2026-08-17 | Variante de casse de `ENVIRONMENT` qui contournait les garde-fous |
| 2026-08-17 | Index non unique sur `resultats` (double ingestion possible) |
| 2026-08-17 | Verrouillage du compte admin après échecs de connexion, journalisé |
| 2026-08-17 | XSS sur la page publique (données importées non échappées) |
| 2026-09-28 | Intégration continue du backend (lint, tests, migrations sur PostgreSQL réel) |
| 2026-09-28 | Administrations suspendues ou résiliées masquées côté public et B2B |
| 2026-09-28 | Chiffrement au repos de la CNIB, de la date et du lieu de naissance dans `resultats` |
| 2026-09-28 | Publication par phase opérationnelle |
| 2026-09-28 | Accès réseau de l'application mobile en version release |

## 3. Points forts constatés

- Validation humaine obligatoire avant toute publication, revalidée côté serveur.
- Isolation entre administrations testée, journal d'audit des actions sensibles.
- Données d'identité chiffrées au repos, recherche par empreinte (HMAC) sans énumération.
- Aucune liste ni recherche par nom côté public : un numéro de PV précis est exigé.
- Intégration continue : couverture des tests supérieure à 90 %, migrations testées
  en aller-retour.

## 4. Ordre de correction proposé

1. **A1, A2, A3** : un seul chantier technique court (configuration de production),
   à faire avant d'installer un serveur.
2. **A4** : faire valider les textes de `docs/legal/`, puis les publier sur le site.
3. **H1, H2, M2, M8** : en même temps que la première installation sur le serveur.
4. Le reste, par priorité, après la signature du premier pilote.
