# Questions ouvertes à trancher

> Rédigé le 2026-12-11, sur le modèle de LDS Connect. Ce document rassemble les
> décisions dispersées dans `docs/PIVOT_SAAS_B2G.md` § 9, `docs/ROADMAP.md`,
> `docs/CIL.md`, `docs/ANALYSE_MARCHE.md` et `CLAUDE.md`.
> Chaque point indique **qui tranche** et la **valeur provisoire** appliquée
> aujourd'hui par le code ou les documents. Quand une question est tranchée, la
> reporter ici avec sa date, puis dans le document concerné.

## Juridique et institutionnel

| # | Question | Qui tranche | Valeur provisoire |
|---|---|---|---|
| 1 | **Structure juridique** : SAS ou SARL ? LUPORA Group est-elle déjà enregistrée, et Faso Résultats en est-il une activité ? | Porteur du projet + conseil juridique | Aucune structure. **Bloque** la CIL, l'ANSSI, Orange Business et les marchés publics |
| 2 | **Déclaration CIL** en ligne : qui la signe, et quand ? | Porteur du projet | Non déposée ; contenu prêt dans `docs/CIL.md` |
| 3 | **Saisine de l'ANSSI** par courrier | Porteur du projet | Modèle prêt (`docs/courriers/05_anssi.md`), non envoyé |
| 4 | **Convention de sous-traitance** type avec chaque administration (responsable de traitement) | Conseil juridique + première administration | Non rédigée |
| 5 | **Pages légales** : validation des brouillons | Conseil juridique | Brouillons dans `docs/legal/`, non publiés |

## Données personnelles

| # | Question | Qui tranche | Valeur provisoire |
|---|---|---|---|
| 6 | **Durée de conservation des résultats** publiés | Chaque administration + CIL | Aucune purge (audit, point M6) |
| 7 | **Durée de conservation des comptes candidats** inactifs | CIL | 2 ans (`candidat_purge_inactivite_jours`) |
| 8 | **Historique d'une administration qui résilie** : suppression, export ou archivage ? | Contrat type | Candidatures purgées 6 mois après la résiliation ; résultats non traités |
| 9 | **Seconde donnée de vérification** pour consulter un résultat (date de naissance, comme le portail officiel du CEP) | Porteur du projet + première administration | Numéro de PV + jury uniquement (décision du 2026-07-03, à réévaluer avant un grand volume) |
| 10 | **Demander le jury** au candidat à l'inscription | Première administration | Non demandé ; désambiguïsation par CNIB, date de naissance ou OTP |
| 11 | **Fichiers sources** sur disque : chiffrer, ou supprimer après publication ? | Porteur du projet + CIL | Conservés en clair (traçabilité) |
| 12 | **Adresse du délégué à la protection des données** | Porteur du projet | Valeur provisoire `dpo@fasoresultats.bf` |

## Commercial

| # | Question | Qui tranche | Valeur provisoire |
|---|---|---|---|
| 13 | **Grille tarifaire** : les anciens documents parlaient de 3 à 30 M FCFA/an, la fiche Faso Digital de 2 à 5 M | Porteur du projet | **2 à 5 M FCFA/an**, intégration 800 000 FCFA (`docs/MODELE_ECONOMIQUE.md`) |
| 14 | **Tarif pour les très gros volumes** (Fonction publique : plus de 2 millions de candidatures) | Porteur du projet | 5 M FCFA ; complément sur devis proposé |
| 15 | **SMS** : refacturé à 50 F par pack prépayé, ou inclus dans l'abonnement ? | Porteur du projet + premiers clients | 50 F par SMS, packs prépayés |
| 16 | **Cible du premier pilote** : forces de défense et de sécurité, Fonction publique, BEPC/BAC, ou petit organisateur ? | Porteur du projet | Ordre proposé dans `docs/CALENDRIER_2027.md` § 5 |
| 17 | **Tarif de l'API** pour les médias | Porteur du projet + médias | Accès gratuit limité ; Pro à 50 000 F/mois proposé |
| 18 | Le pitch annonce **96 % de couverture de tests** ; la mesure réelle est d'environ 92 % | Porteur du projet | Corriger le pitch, ou annoncer « plus de 90 % » |
| 19 | Les prix du deck de présentation diffèrent de ceux de la fiche Faso Digital | Porteur du projet | Aligner le deck sur `docs/MODELE_ECONOMIQUE.md` |

## Prestataires et hébergement

| # | Question | Qui tranche | Valeur provisoire |
|---|---|---|---|
| 20 | **Hébergeur au Burkina** : IKA Cloud ou un autre ? Accès root confirmé ? | Porteur du projet | Piste IKA Cloud, aucun devis concurrent |
| 21 | **Nom de domaine** : `faso-resultats.bf` ou `fasoresultats.bf` ? | Porteur du projet | Les deux coexistent dans le code et les documents (audit, point B1) |
| 22 | **Opérateur SMS** : Orange Business d'abord, puis Moov et Telecel ? Qui souscrit (Faso Résultats ou l'administration) ? | Porteur du projet + première administration | Orange Business ; envoi simulé (stub journalisé) |
| 23 | **Code USSD** (ARCEP) et infrastructure dédiée | Porteur du projet | Non demandé (Phase 4) |
| 24 | **Comptes développeur** Google Play et Apple : au nom de qui ? | Porteur du projet | Aucun ; l'APK est distribué en test |

## Produit

| # | Question | Qui tranche | Valeur provisoire |
|---|---|---|---|
| 25 | **Écran super-admin** (créer et suspendre les administrations, clés API) ou API seule ? | Porteur du projet | API seule |
| 26 | **Double authentification** pour les agents des administrations | Porteur du projet | Absente (audit, point M1) |
| 27 | **Espace établissement** (Phase 3) : liste officielle des établissements à obtenir auprès du ministère | Ministère de l'Éducation | Non commencé |
| 28 | **Restructuration des routes** de l'API par administration (`docs/PIVOT_SAAS_B2G.md` § 2.5) | Porteur du projet | Différée tant qu'aucun partenaire externe n'utilise l'API |
