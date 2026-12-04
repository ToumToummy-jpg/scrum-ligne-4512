# Fiche Réflexe : Alerte « Capteur figé »

- **Équipement concerné** : Capteurs vibratoires (Réducteur axe 2, Ventilateur four, puis Broche / Convoyeur en Lot 2)
- **Durée totale estimée** : 6 minutes

## 1. Définition : Qu'est-ce qu'un « capteur figé » ?
Une alerte **« capteur figé »** signifie que la valeur remontée toutes les heures reste **strictement identique** sur plusieurs cycles consécutifs.
- **[IMPORTANT]** Ce n'est généralement **pas une panne mécanique** de la machine, mais un **défaut d'alimentation, de câblage ou de communication réseau**.

## 2. Sécurité (OBLIGATOIRE)
- [ ] Avant toute manipulation sur un boîtier électrique ou un câble en zone machine, respecter les règles de **consignation** de l'équipement associé.

## 3. Étapes de vérification électrique et réseau
1. **Alimentation et voyants** *(2 min)* : Vérifier que le boîtier d'acquisition est sous tension et observer l'état des voyants (alimentation `[OK]` / défaut `[ALERTE]`).
2. **Câblage et connectique** *(2 min)* : Contrôler visuellement que le câble du capteur n'est ni débranché, ni pincé, ni endommagé.
3. **Remontée réseau** *(2 min)* : Vérifier sur la supervision que l'horodatage de la dernière mesure est récent et que la liaison réseau vers la GMAO est active.

## 4. Critère d'escalade vers le fournisseur
- **[ESCALADE] Contacter le responsable maintenance et le fournisseur des capteurs** si :
  - L'alimentation et le câblage sont conformes mais la valeur reste figée après redémarrage du boîtier.
  - L'intervention à distance du fournisseur doit passer **exclusivement par le portail de télémaintenance sécurisé (2FA + journalisation)**.

---
*Relu par : Edouard DUTUS*