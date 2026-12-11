# Les « plateformes » de Faso Résultats : qui utilise quoi ?

> Rédigé le 2026-12-11, sur le modèle du document équivalent de LDS Connect. À montrer
> tel quel à une administration qui demande « concrètement, qu'est-ce qu'on utilise ? ».

**En une phrase :** Faso Résultats, c'est **un site web** (une seule adresse), **une
application mobile** Android et iOS, et plus tard **le SMS et l'USSD**, tous branchés
sur le même moteur. Chaque administration a son espace privé pour publier. Le candidat
consulte gratuitement, avec ou sans compte.

```
   Candidats, parents, établissements               Administrations clientes
   ─────────────────────────────────               ────────────────────────
   SITE PUBLIC (sans compte)                        ESPACE ADMINISTRATION
   ─ examens et concours disponibles                 (admin.html, ordinateur)
   ─ consultation par n° de PV / récépissé           ─ créer un examen et ses phases
   ─ suivi phase par phase                           ─ importer PDF / Excel / scan
                                                     ─ prévisualiser, corriger
   ESPACE CANDIDAT (compte, code SMS)                ─ publier (validation humaine)
   ─ tous ses concours au même endroit               ─ clôturer une phase
   ─ alerte à chaque publication
                                                    ÉQUIPE FASO RÉSULTATS (super-admin)
   APPLICATION MOBILE (Android / iOS)                ─ créer les administrations
   ─ consultation rapide, compte candidat            ─ suspendre / résilier
   ─ fonctionne en connexion faible                  ─ émettre les clés API partenaires

   SMS / USSD (à venir, contrat opérateur)          PARTENAIRES (médias…)
                                                     ─ API avec clé, quota quotidien
                    │                                         │
                    └──────────────┬──────────────────────────┘
                                   │
                        API  /api/v1  (le « moteur »)
               règles, validation, cache, limites, journal d'audit
                                   │
                    PostgreSQL (données chiffrées) + Redis (cache)
                       hébergés au Burkina Faso
```

## Les espaces, un par un

| Espace | Adresse | Pour qui | Appareil | Compte | État |
|---|---|---|---|---|---|
| **Site public** | `/` (`index.html`) | Tout le monde | Téléphone ou ordinateur | Non : numéro de PV ou de récépissé (et jury si demandé) | Livré |
| **Espace candidat** | `/candidat.html` | Candidats qui veulent suivre plusieurs concours | Téléphone ou ordinateur | Oui : téléphone + code SMS | Livré, mais la connexion attend le branchement du SMS en production |
| **Application mobile** | Play Store / App Store (à publier) | Candidats | Téléphone | Facultatif | Livrée en test (APK) ; notifications et consultation par SMS désactivées jusqu'à la Phase 2 |
| **Espace administration** | `/admin.html` | Agents de l'administration cliente | Ordinateur de préférence | Oui : e-mail + mot de passe | Livré |
| **Administration de la plateforme** | API (`/api/v1/admin/administrations`, `/partenaires`) | Équipe Faso Résultats | Ordinateur | Super-admin | Livré, **sans écran** : passe par l'API (`docs/GUIDE_LOCAL.md` § 6) |
| **API partenaires** | `/api/v1/b2b/…` | Médias, établissements, partenaires | Serveur du partenaire | Clé API | Fondation livrée, grille tarifaire à valider (`docs/MODELE_ECONOMIQUE.md` § 2.4) |
| **SMS / USSD** | Numéro court (à obtenir) | Candidats sans Internet (~78 % de la population) | Tout téléphone | Non | Bloqué : contrat Orange Business, code USSD ARCEP |

## Qui fait quoi dans une administration cliente ?

| Rôle | Ce qu'il peut faire |
|---|---|
| Administrateur de l'administration | Tous les droits sur les examens et résultats de son administration (les comptes des agents sont créés par l'équipe Faso Résultats) |
| Opérateur d'import | Importer les fichiers, vérifier et corriger l'aperçu |
| Opérateur de publication | Décider de publier ou de retirer une liste, clôturer une phase |
| Lecteur | Consulter, sans rien modifier |

Chaque administration ne voit **que ses propres examens et résultats**. Ce cloisonnement
est vérifié par des tests automatiques. Côté plateforme, deux rôles existent :
**super-admin** (équipe Faso Résultats) et **support** (lecture seule).

## Le parcours d'une liste de résultats

1. L'administration **crée l'examen**. Pour un concours paramilitaire, elle déclare ses
   phases (épreuves sportives, admissibilité, admission définitive).
2. Elle **importe** le fichier officiel : PDF, Excel ou document scanné.
3. Elle **vérifie l'aperçu** ligne par ligne et corrige si besoin. Les erreurs sont
   recalculées par le serveur.
4. Elle **publie** explicitement. Rien n'est jamais visible avant.
5. Les candidats consultent. Ceux qui ont un compte sont prévenus (par SMS à partir de
   la Phase 2).
6. Pour un concours à phases, l'administration **clôture** la phase quand toutes ses
   listes sont publiées. C'est seulement à ce moment qu'un candidat absent des listes
   voit « ne figure pas sur la liste ».

## Côté technique (pour l'équipe informatique)

| Dossier du dépôt | Ce que c'est | En production |
|---|---|---|
| `backend/` | API FastAPI, imports, règles métier | Conteneur `backend` |
| `frontend/public/` | Site public, espace candidat, espace administration (HTML/JS, sans compilation) | Fichiers servis par le reverse proxy |
| `mobile/` | Application Flutter (Android et iOS) | Magasins d'applications |
| — | Base de données et cache | Conteneurs `db` (PostgreSQL) et `redis` |

Le reverse proxy envoie `/api/…` vers l'API et le reste vers les fichiers du site
(`docs/DEPLOIEMENT.md` § 3). Pour les utilisateurs, il n'y a qu'**une seule adresse**.
