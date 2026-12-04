# Sécurisation de la télémaintenance — Fabricant du four

- **Équipement concerné** : Four de traitement thermique (Ligne OF 4512)
- **Classification sécurité** : **Classe 2 ANSSI** (recommandations **R129** et **R130** applicables)
- **Objectif** : Supprimer l'ancien logiciel de prise en main à distance (accès permanent, mot de passe partagé, sans journalisation) et imposer le passage par le **portail de télémaintenance validé avec 2FA**.

---

## 1. Exigences techniques et sécurité d'accès (ANSSI R129 / R130)

| Exigence | Ancien accès (Supprimé) | Nouvel accès (Portail validé) | Statut |
| :--- | :--- | :--- | :--- |
| **Ouverture de session** | Accès ouvert en permanence | À la demande, rattaché à une **demande GMAO ouverte** (fenêtre bornée à **15 min**, coupure après **10 min** d'inactivité) | `[OBLIGATOIRE]` |
| **Authentification** | Mot de passe unique partagé | **Compte nominatif** par technicien du fabricant + **Double authentification (2FA / TOTP)** | `[OBLIGATOIRE]` |
| **Traçabilité** | Aucun journal | **Journalisation complète** (connexions, ouvertures/fermetures, actions réussies et refusées, horodatage) | `[OBLIGATOIRE]` |
| **Cloisonnement réseau** | PC supervision sur réseau automates | Accès via **bastion en DMZ industrielle** (flux strictement filtrés, aucun accès direct aux automates) | `[OBLIGATOIRE]` |

---

## 2. Périmètre d'actions à distance documenté

Toute intervention du fabricant du four doit respecter strictement ce périmètre défini à l'avance :

| Action | Autorisation | Conditions d'exécution |
| :--- | :--- | :--- |
| Lire l'état du four, les courbes de chauffe et les journaux d'erreurs (télédiagnostic) | `[AUTORISÉ]` | Fenêtre ouverte liée à un ticket GMAO |
| Acquitter une alerte ou relancer un capteur | `[AUTORISÉ]` | Fenêtre ouverte liée à un ticket GMAO |
| Diagnostiquer et ajuster des paramètres de régulation non critiques | `[AUTORISÉ]` | Présence et accord du technicien / responsable sur site |
| Modifier le programme automate, du robot ou de sécurité (`API-S`) | `[INTERDIT]` | Intervention physique sur site uniquement |
| Démarrer ou redémarrer un équipement à distance | `[INTERDIT]` | Risque humain et matériel — consignation/essai sur site |
| Installer un logiciel tiers ou contourner le portail | `[INTERDIT]` | Bloqué techniquement et journalisé |

---

## 3. Plan de bascule et suppression de l'ancien logiciel

- [ ] **Désinstaller** l'ancien logiciel de prise en main à distance sur le PC de supervision (`SUP`).
- [ ] **Fermer** les règles de redirection / ports associés sur le pare-feu et supprimer l'ancien mot de passe partagé.
- [ ] **Créer** les comptes nominatifs avec jeton 2FA (TOTP + codes de secours) pour les intervenants du fabricant du four.
- [ ] **Tester** une fenêtre d'intervention complète (GMAO → Portail 2FA → Lecture état → Fermeture → Clôture GMAO) et vérifier le journal.

---

## 4. Validation formelle — Responsable sécurité du groupe

> L'accès du fabricant du four via le portail de télémaintenance est autorisé sous réserve du respect du périmètre ci-dessus et de la suppression effective de l'ancien logiciel.

- **Nom du Responsable sécurité** : `___________________________`
- **Décision** : `[ ] VALIDÉ` · `[ ] REFUSÉ (préciser motif)`
- **Date et signature** : `____ / ____ / 2026`

---
*Relu par : Tom MARBEUHAN