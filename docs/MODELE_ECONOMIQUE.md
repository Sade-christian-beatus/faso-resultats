# Modèle économique — Faso Résultats

> Rédigé le 2026-12-11. **Remplace la grille tarifaire de `docs/PIVOT_SAAS_B2G.md` § 3**
> (abonnements de 3 à 30 M FCFA/an, intégration de 2 à 5 M). Les prix retenus par le
> porteur du projet pour la fiche Faso Digital sont : abonnement de **2 à 5 M FCFA par
> administration et par an**, intégration à **800 000 FCFA par déploiement**, SMS à
> **50 FCFA** payé par l'administration.
> Les projections du § 6 sont des **hypothèses de travail**, pas des engagements.

---

## 1. Principes adaptés au contexte burkinabè

1. **Le candidat ne paie jamais pour son résultat officiel.** L'État insiste sur la
   gratuité de la consultation, et les arnaques aux « résultats avant l'heure » payants
   sont un vrai problème. Faire payer les familles (SMS surtaxé) serait mal perçu et
   difficile à défendre en audience. C'est donc l'administration qui paie.
2. **Un prix qui passe sans appel d'offres lourd.** Un abonnement de 2 à 5 M FCFA reste
   un petit montant pour un budget d'examens (plus de 27 milliards FCFA pour les
   examens scolaires 2026). Il peut relever d'une procédure simplifiée (demande de
   cotation ou de prix). Les seuils exacts sont à vérifier auprès de la DGCMEF avant
   chaque offre.
3. **Se protéger des délais de paiement publics.** Les paiements du Trésor peuvent
   prendre plusieurs mois. Pour limiter le risque :
   - les SMS sont vendus en **packs prépayés** ;
   - l'intégration est facturée **à la signature** ;
   - une avance est demandée sur l'abonnement quand le cadre du marché le permet.
4. **Un premier pilote gratuit, mais contractualisé.** Il est échangé contre une
   convention, une attestation de bonne exécution et le droit de citer
   l'administration comme référence.

## 2. Les sources de revenus

### 2.1 Abonnement annuel par administration (revenu principal)

| Formule | Pour qui | Volume indicatif | Prix FCFA/an |
|---|---|---|---|
| **Essentiel** | École nationale, entreprise publique, petit concours | jusqu'à 20 000 candidats/an | **2 000 000** |
| **Standard** | Police, Gendarmerie, Office du BAC | jusqu'à 100 000 candidats/an | **3 500 000** |
| **Grand volume** | BEPC, Fonction publique, Armée | plus de 100 000 candidats/an | **5 000 000** |

Les trois formules comprennent :

- l'espace administration isolé ;
- les imports PDF, Excel et OCR avec validation humaine ;
- la publication par phase ;
- la consultation web et mobile ;
- le compte candidat unifié ;
- l'hébergement au Burkina ;
- le support pendant les jours de proclamation.

**À trancher :** au-delà de ~300 000 candidats (Fonction publique : plus de
2 millions de candidatures), 5 M FCFA devient très bas au regard de la charge
d'infrastructure et de support. Option proposée : 5 M + complément sur devis,
ou formule « Fonction publique » dédiée.

### 2.2 Intégration (une fois par déploiement)

**800 000 FCFA** par déploiement, facturés à la signature. Le forfait comprend :

- le paramétrage de l'administration (identité, examens, phases) ;
- l'adaptation des modèles d'import à ses fichiers réels ;
- la formation de deux opérateurs (import, validation, publication) ;
- une répétition générale avant la première proclamation.

Une connexion à un autre système de l'administration (ex. e-Concours) est chiffrée à
part, sur devis.

### 2.3 SMS (à l'usage, payé par l'administration)

- **50 FCFA par SMS** envoyé : notification de résultat et code de connexion.
- Coût d'achat Orange Business constaté : **8 à 17 FCFA** par SMS selon le palier
  (`docs/ROADMAP.md` § Phase 2). La marge brute est donc d'environ 33 à 42 FCFA par
  SMS.
- SMS vendus en **packs prépayés**, par exemple 10 000 SMS = 500 000 FCFA. L'envoi
  s'arrête à épuisement du pack : un garde-fou de quota est déjà prévu dans la Phase 2.
- ⚠️ Rien n'est facturable tant que le contrat Orange Business n'est pas signé (il
  exige le RCCM et l'IFU).

### 2.4 API pour les médias et partenaires (revenu complémentaire)

Proposition :

- **Accès gratuit**, avec un quota quotidien limité et la mention « Source : Faso
  Résultats » obligatoire. Le but est la diffusion : la presse en ligne relaie
  aujourd'hui les listes en PDF.
- **Accès Pro à 50 000 FCFA/mois**, avec un quota élevé.

Le mécanisme technique existe déjà : clés API, quota quotidien par clé et `tier`
configurables par le super-admin. La grille ci-dessus reste à valider avec un ou deux
médias.

### 2.5 Ce qui est volontairement exclu

- **SMS surtaxé payé par le candidat**, pour les raisons du § 1.1. Il ne serait
  envisageable qu'à la demande explicite d'une administration, et jamais pour le
  résultat lui-même.
- **Publicité** sur les pages de résultats : incompatible avec un service public et
  avec la confiance attendue.
- **Revente de données** : interdite (CIL) et contraire au projet.

## 3. Ce que ça coûte à l'administration, ramené au candidat

| Cas (volumes 2026) | Abonnement | Coût par candidat |
|---|---|---|
| BEPC (~218 000 candidats), Grand volume | 5 000 000 | ~23 FCFA |
| BAC (~106 000 candidats), Grand volume | 5 000 000 | ~47 FCFA |
| Concours Police (2 000 places, ~50 000 candidats estimés) | 3 500 000 | ~70 FCFA |

C'est moins cher qu'un seul trajet vers un centre de proclamation. L'argument est à
utiliser en audience, avec des volumes revérifiés sur les communiqués officiels.

## 4. Coûts de fonctionnement (hors rémunération de l'équipe)

| Poste | Coût annuel estimé | Base |
|---|---|---|
| Serveur au Burkina (VPS Premium IKA Cloud, 4 cœurs, 8 Go) | ~1 000 000 | 83 300 F/mois (devis consulté le 2026-08-17) |
| Serveur de recette (VPS Starter) | ~550 000 | 45 700 F/mois |
| Nom de domaine `.bf` | ~17 000 | à confirmer (enregistrement ou annuel) |
| Comptes développeur Apple (annuel) et Google (une fois) | ~75 000 | 99 $/an + 25 $ |
| Comptabilité et obligations fiscales de la société | à chiffrer | dépend de la forme (SAS/SARL) |
| SMS | 8 à 17 F par SMS | répercuté sur l'administration (§ 2.3) |

Les frais fixes, hors équipe, sont d'environ **2 à 3 M FCFA/an**. Un seul abonnement
Essentiel avec son intégration (2,8 M FCFA) les couvre.

## 5. Utilisation du financement demandé (1 500 000 FCFA)

Répartition proposée, à ajuster selon les devis réels :

| Poste | Montant indicatif |
|---|---|
| Création de la structure juridique (RCCM, IFU) — débloque CIL, ANSSI, Orange, marchés publics | 400 000 |
| Serveur de recette au Burkina, 6 mois + nom de domaine | 300 000 |
| Test de charge réel avant le premier pilote | 150 000 |
| Comptes Apple/Google et publication de l'application | 75 000 |
| Prospection (déplacements, impressions, dépôt des courriers, démonstrations) | 375 000 |
| Réserve (premier pack SMS du pilote) | 200 000 |

## 6. Projection sur 3 ans (hypothèses)

| | 2027 | 2028 | 2029 |
|---|---|---|---|
| Clients payants | 1 Essentiel (+ 1 pilote gratuit) | 2 Essentiel, 1 Standard, 1 Grand volume | 3 Essentiel, 2 Standard, 2 Grand volume |
| Abonnements | 2 000 000 | 12 500 000 | 23 000 000 |
| Intégrations (nouveaux clients) | 800 000 | 2 400 000 | 2 400 000 |
| SMS vendus (nombre × 50 F) | 20 000 → 1 000 000 | 300 000 → 15 000 000 | 600 000 → 30 000 000 |
| API Pro | 0 | 600 000 | 1 200 000 |
| **Chiffre d'affaires** | **~3 800 000** | **~30 500 000** | **~56 600 000** |
| Coût d'achat SMS (~15 F) | ~300 000 | ~4 500 000 | ~9 000 000 |

Le pilote converti en client payant l'année suivante explique l'essentiel du saut
de 2028. Les hypothèses sont fragiles : le cycle de décision public peut prendre de
6 à 18 mois, et un seul client Grand volume fait varier l'année de 5 M FCFA.

## 7. Risques et parades

| Risque | Parade |
|---|---|
| L'État étend lui-même son portail CEP au BEPC et au BAC | Se positionner en complément : SMS, application, phases, organisateurs non équipés (`docs/ANALYSE_MARCHE.md` § 6.1) |
| Paiements publics tardifs | Packs SMS prépayés, intégration à la signature, avance négociée |
| Pas de structure juridique (bloque contrats, CIL, Orange) | Priorité n° 1 du financement (§ 5) |
| Dépendance à un seul opérateur SMS | Interface d'envoi déjà isolée : Moov et Telecel branchables ensuite |
| Développeur principal unique | Documentation d'exploitation (`docs/GUIDE_LOCAL.md`, `docs/DEPLOIEMENT.md`), équipe de 5 à présenter |
