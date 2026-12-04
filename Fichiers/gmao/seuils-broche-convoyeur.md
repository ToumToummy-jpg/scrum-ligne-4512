# Calibration des seuils d'alerte — Broche & Convoyeur

- **Équipements concernés** :
  - Broche du centre d'usinage *(27 h d'arrêt / 3 interventions sur 12 mois)*
  - Convoyeur de sortie *(12 h d'arrêt / 9 interventions sur 12 mois)*
- **Seuil par défaut du fournisseur** : **4,5 mm/s** pendant **3 heures** consécutives
- **Prérequis calendrier** : Pose des capteurs en **Semaine 8** + **3 semaines de mesures réelles** (exploitation à partir de la **Semaine 11**)
- **Objectif** : Ajuster les seuils d'alerte GMAO à partir des mesures réelles pour éviter les fausses alertes tout en détectant les dérives avant la casse.

---

## 1. Suivi de la période d'observation (3 semaines post-pose)

- [ ] **Semaine 8** : Pose et mise en service des capteurs (remontée horaire vérifiée dans la supervision).
- [ ] **Semaines 9 à 11** : Collecte des mesures en conditions normales de production (brides et bagues, 2 équipes de 5 h à 19 h).
- [ ] **Export des données** : Extraction de l'historique vibratoire des 3 semaines (ligne de base, pics au démarrage, variations selon la charge).

---

## 2. Analyse conjointe avec le fournisseur des capteurs

- **Modalité d'intervention** : Session d'analyse à distance via le **portail de télémaintenance sécurisé (2FA + journalisation)**, rattachée à une demande GMAO.
- **Points à analyser** :
  1. Niveau vibratoire moyen en fonctionnement nominal (mm/s).
  2. Amplitude des pics transitoires normaux (changement d'outil sur la broche, démarrage en charge sur le convoyeur).
  3. Fréquence des faux positifs générés au seuil par défaut de `4,5 mm/s`.

---

## 3. Tableau de validation des seuils (GMAO)

| Équipement | Seuil par défaut | Moyenne mesurée (3 sem.) | Nouveau seuil d'alerte | Temporisation retenue | Statut (accessible) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Broche du centre d'usinage** | 4,5 mm/s (3 h) | `___ mm/s` | `___ mm/s` | `___ h` | `[EN ATTENTE S11]` |
| **Convoyeur de sortie** | 4,5 mm/s (3 h) | `___ mm/s` | `___ mm/s` | `___ h` | `[EN ATTENTE S11]` |

### Légende des statuts (sans couleur seule)
- **`[EN ATTENTE S11]`** : Période de 3 semaines de mesures en cours.
- **`[VALIDÉ]`** : Seuil validé conjointement (responsable maintenance + fournisseur) et paramétré en GMAO.
- **`[À AJUSTER]`** : Fausses alertes constatées après réglage, nouvelle passe d'affinage requise.

---

## 4. Paramétrage GMAO et mise à jour documentaire

- [ ] Saisir les nouveaux seuils validés dans le paramétrage des règles d'alerte GMAO.
- [ ] Mettre à jour la fiche réflexe broche (`fiches/fiche-reflexe-broche.md`) avec le seuil définitif (remplacer le seuil provisoire de 4,5 mm/s).
- [ ] Vérifier pendant 1 semaine l'absence de fausse alerte avant clôture de la story.

- **Validé par (Responsable maintenance)** : `___________________________`
- **Validé par (Fournisseur capteurs)** : `___________________________`
- **Date de mise en production GMAO** : `____ / ____ / 2026`

---
*Relu par : [Prénom NOM du relecteur]*
