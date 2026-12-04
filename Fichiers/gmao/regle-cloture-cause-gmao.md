# Règle GMAO : Saisie obligatoire de la cause à la clôture

- **Objectif** : Supprimer les demandes clôturées sans motif (15 sur 24 au cours des 12 derniers mois) afin de fiabiliser l'analyse des pannes sur la ligne OF 4512.

## 1. Règle de blocage à la clôture
- [ ] Le champ **`Cause de l'intervention`** est **obligatoire** pour passer une demande au statut `Clôturée`.
- [ ] Toute tentative de clôture avec un champ vide est bloquée avec le message : `[BLOQUÉ] Veuillez sélectionner une cause dans la liste avant de clôturer.`

## 2. Liste déroulante des causes standardisées
1. `Usure mécanique / vieillissement`
2. `Désalignement / déréglage` (ex. bande de convoyeur)
3. `Défaut de lubrification / graissage`
4. `Défaut capteur / communication (capteur figé)`
5. `Encrassement / corps étranger`
6. `Erreur opérateur / mauvais réglage`
7. `Fausse alerte / seuil à ajuster`

## 3. Procès-verbal de test (3 demandes types)

| N° Test | Scénario testé | Cause sélectionnée | Résultat |
| :--- | :--- | :--- | :--- |
| **Test 1** | Clôture sans saisir de cause | *(Vide)* | `[OK]` Clôture bloquée par la GMAO |
| **Test 2** | Déraillement bande convoyeur | `Désalignement / déréglage` | `[OK]` Clôture validée et enregistrée |
| **Test 3** | Perte signal horaire capteur | `Défaut capteur / communication` | `[OK]` Clôture validée et enregistrée |

---
*Relu par : Tom MARBEUHAN*
