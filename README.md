# Test Technique — Développement Odoo

## Introduction

Une entreprise utilise Odoo pour gérer :
- ses opérations logistiques
- ses points de vente (POS)
- ses équipements employés

Votre mission consiste à réaliser **2 sujets parmi les 3 proposés**.

Les modules doivent être compatibles avec :
- Odoo 14
- Community ou Enterprise

---

# Instructions

Le candidat doit :
- choisir 2 sujets
- développer les modules demandés
- fournir un README expliquant les choix techniques
- respecter les bonnes pratiques Odoo

---

# Sujet 1 — Optimisation des Réservations Stock

## Module à développer

```bash
stock_allocation_optimizer
```

---

# Objectif

Améliorer et sécuriser les réservations de stock.

---

# Fonctionnalités demandées

## 1. Priorité des commandes

Ajouter un champ :

```python
allocation_priority
```

Valeurs :
- Normal
- Prioritaire
- Urgent

---

## 2. Règles de réservation

Lors de la réservation :
- les commandes urgentes doivent être prioritaires
- utiliser FEFO si applicable
- sinon FIFO
- limiter la fragmentation des réservations

---

## 3. Gestion des conflits

Le système doit éviter :
- double réservation
- stock négatif incohérent
- corruption des quantités réservées

---

## 4. Reporting

Créer un menu :

```bash
Stock > Reporting > Allocation Analysis
```

Ajouter :
- vue liste
- vue graphique
- vue pivot

---

## 5. Performance

Le système doit rester performant avec :
- plusieurs millions de mouvements
- plusieurs centaines de milliers de produits

---

## Contraintes

Éviter :
- recherches ORM dans des boucles
- requêtes SQL inutiles
- traitements unitaires massifs

---

# Sujet 2 — Synchronisation Temps Réel du Stock POS

## Module à développer

```bash
pos_realtime_stock_sync
```

---

# Objectif

Synchroniser en temps réel les quantités disponibles dans tous les POS ouverts.

---

# Contexte métier

Plusieurs POS utilisent :
- le même emplacement de stock
- le même stock principal

Le stock affiché dans les POS doit toujours correspondre au stock réel disponible dans Odoo.

---

# Exemple métier

## Situation initiale

| Produit | Stock disponible |
|---|---|
| Produit A | 10 Kg |

---

## Cas 1 — Vente POS

POS 1 valide :

```text
2 Kg
```

Tous les POS doivent immédiatement afficher :

```text
Produit A = 8 Kg
```

---

## Cas 2 — Livraison backend

Une livraison retire :

```text
3 Kg
```

Tous les POS doivent immédiatement afficher :

```text
Produit A = 5 Kg
```

---

## Cas 3 — Réception fournisseur

Une réception ajoute :

```text
20 Kg
```

Tous les POS doivent immédiatement afficher :

```text
Produit A = 25 Kg
```

---

# Sources de synchronisation

Les POS doivent être synchronisés lorsqu’un mouvement de stock est validé depuis :

- une commande POS
- une commande client (`sale.order`)
- une livraison (`stock.picking`)
- un transfert interne
- une réception fournisseur
- un ajustement d’inventaire

---

# Fonctionnalités demandées

## 1. Affichage du stock dans le POS

Afficher :
- la quantité disponible
- l’unité de mesure

---

## 2. Synchronisation temps réel

Lorsqu’un mouvement impacte le stock :
- tous les POS ouverts doivent recevoir la mise à jour immédiatement

---

## 3. Synchronisation intelligente

Le système doit :
- détecter les produits impactés
- notifier uniquement les POS concernés
- limiter le trafic réseau

---

## 4. Performance

Le système doit rester fluide avec :
- plusieurs milliers de produits
- plusieurs POS ouverts simultanément

---

## Contraintes

Éviter :
- rechargement complet des produits
- polling agressif
- appels RPC inutiles

---

# Sujet 3 — Gestion des Équipements Employés

## Module à développer

```bash
employee_equipment_management
```

---

# Objectif

Gérer les équipements attribués aux employés.

---

# Contexte métier

L’entreprise fonctionne en télétravail.

Chaque employé reçoit du matériel informatique :
- PC
- souris
- clavier
- écran
- connexion internet
- onduleur
- etc.

Tous les équipements doivent être gérés via le module Stock.

---

# Gestion des séries et lots

Tous les équipements doivent posséder :
- un numéro de série unique
OU
- un lot unique

---

# Règle métier principale

Un équipement déjà attribué à un employé :
- ne peut PAS être directement transféré vers un autre employé
- doit obligatoirement revenir au stock principal avant toute réaffectation

---

# Exemple

❌ Interdit :

```text
Employé A -> Employé B
```

✅ Autorisé :

```text
Employé A -> Stock principal -> Employé B
```

---

# Fonctionnalités demandées

## 1. Attribution des équipements

Le système doit permettre :
- l’attribution d’équipements
- le retour des équipements
- la récupération du matériel
- la traçabilité complète

---

## 2. Historique des équipements

Le système doit permettre de rechercher :

```text
PC Lenovo 2301
Série : 12053301
```

Et savoir :
- quels employés ont utilisé cet équipement
- dates d’attribution
- dates de retour
- état actuel
- emplacement actuel

---

## 3. Criticité des employés

Chaque employé possède un niveau de criticité :
- Level 1
- Level 2
- Level 3

---

## 4. Règles automatiques par criticité

### Level 1

Minimum requis :
- 1 PC avec minimum 8 Go RAM
- 1 box internet 80 Go/mois
- 1 clavier
- 1 souris

---

### Level 2

Level 1 +
- PC minimum 16 Go RAM
- connexion fibre
- 1 onduleur

---

### Level 3

Level 2 +
- 2 onduleurs
- 1 box internet backup

---

## 5. Vérification automatique

Le système doit vérifier automatiquement :
- si l’employé possède les équipements requis
- si les configurations minimales sont respectées

---

## 6. Alertes stock

Afficher des alertes visuelles selon le stock disponible.

### Exemple

| Quantité | Couleur |
|---|---|
| <= 1 | Rouge |
| <= 5 | Vert |
| >= 10 | Bleu |

---

## 7. Reporting

Créer des rapports permettant de voir :
- stock disponible
- stock attribué
- matériel retourné
- matériel perdu
- matériel en réparation
- équipements manquants

---

# Contraintes techniques générales

Le système doit :
- utiliser les mouvements stock Odoo
- utiliser correctement les lots/séries
- éviter la duplication de logique native
- rester cohérent avec les modules natifs Odoo

---

# Interdictions

❌ modification directe du code source Odoo  
❌ bypass des mouvements stock  
❌ désactivation des séries/lots  
❌ rechargement complet du POS après chaque vente  
❌ polling agressif  
❌ `sudo()` inutile  
❌ logique métier dans XML  

---


---

# Configuration des modules

Chaque module doit disposer d’un menu de configuration permettant :
- d’activer ou désactiver les fonctionnalités principales
- d’activer ou désactiver certaines automatisations
- de configurer les paramètres métier principaux

Les paramètres doivent être accessibles depuis :

```bash
Configuration
```

ou via les paramètres du module concerné.

---

## Exemples attendus

### Module Stock
- activer/désactiver les priorités de réservation
- activer/désactiver FEFO/FIFO
- configurer les seuils de réservation

---

### Module POS

La configuration doit être gérée individuellement pour chaque Point de Vente (POS), et non globalement.

Chaque POS doit pouvoir :
- activer/désactiver la synchronisation temps réel
- activer/désactiver les notifications
- configurer le comportement ou la stratégie de synchronisation
- définir les paramètres spécifiques liés au stock et aux mises à jour temps réel

---

### Module Équipements Employés
- activer/désactiver les contrôles de criticité
- activer/désactiver les alertes stock
- configurer les seuils d’alerte



---

# Tests unitaires

Chaque fonctionnalité développée doit être accompagnée de tests unitaires adaptés.

Le candidat devra fournir :
- des tests backend
- des tests des règles métier
- des tests des workflows critiques
- des tests des synchronisations importantes

---

## Exemples attendus

### Module Stock
- tests des priorités de réservation
- tests FEFO/FIFO
- tests de conflits de réservation
- tests de cohérence des quantités

---

### Module POS
- tests de synchronisation temps réel
- tests multi-session POS
- tests des mises à jour stock
- tests des paramètres spécifiques par POS

---

### Module Équipements Employés
- tests d’attribution d’équipements
- tests de retour vers stock principal
- tests de blocage des transferts directs employé → employé
- tests des règles de criticité
- tests des alertes stock


# Documentation

Créer un fichier :

```bash
README.md
```

Expliquant :
- architecture choisie
- workflow utilisé
- mécanisme temps réel
- optimisations réalisées
- limites connues

---

# Bonus

## Bonus 1 — Notification visuelle POS

Afficher une notification lorsqu’un stock change.

Valeur : 2 points bonus

---

## Bonus 2 — QR Code Équipements

QR Code pour identifier rapidement un équipement.

Valeur : 3 points bonus

---

## Bonus 3 — Maintenance Équipements

Gestion des équipements en panne ou réparation.

Valeur : 5 points bonus

---

## Bonus 4 — Migration Odoo 19

Documenter les adaptations nécessaires pour migrer les modules vers Odoo 19.

Valeur : 5 points bonus

---

# Livraison

## Dépôt Git

Créer une branche :

```bash
git checkout -b votre_prenom
```

---

# Livrables

Le dépôt doit contenir :
- les modules développés
- README
- instructions d’installation
- manuel d’utilisation destiné aux utilisateurs non techniques
- données de démonstration éventuelles

---

# Évaluation

| Rubrique | Points |
|---|---|
| Architecture | 5 |
| Backend Odoo | 5 |
| Stock / Lots / Séries | 5 |
| POS Frontend | 5 |
| Temps réel / Synchronisation | 5 |
| Workflow métier | 5 |
| Reporting | 3 |
| Performance | 5 |
| Qualité du code | 3 |
| Documentation | 2 |
| Migration Odoo 19 (Bonus) | 5 |

---

# Important

Une attention particulière sera portée :
- à la qualité d’architecture
- à la robustesse métier
- aux performances
- à la maintenabilité du code
- à la cohérence avec les modules natifs Odoo

---

# Conseil

Expliquez vos choix techniques dans le README.

Les arbitrages et réflexions techniques font partie intégrante de l’évaluation.
