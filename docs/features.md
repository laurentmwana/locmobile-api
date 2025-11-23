# **LOCMOBILE – Features List**

### **1. Authentification & Gestion des comptes**

**Détails :**

* Inscription (Tenant, Owner, Admin)
* Connexion / Déconnexion
* Réinitialisation du mot de passe
* Gestion des rôles et permissions
* Profil utilisateur (avatar, infos personnelles)

---

### **2. Gestion des Clients (Tenants)**

**Détails :**

* Ajouter / modifier / supprimer un locataire
* Lier un locataire à un compte utilisateur
* Historique des contrats et paiements du locataire
* Notifications de loyer et contrat

---

### **3. Gestion des Propriétaires (BuildingClient)**

**Détails :**

* Ajouter / modifier / supprimer un propriétaire
* Lier à un compte utilisateur
* Voir tous les bâtiments et unités
* Historique des paiements reçus
* Notifications sur loyer payé, locataire en retard, contrat expiré

---

### **4. Gestion des Bâtiments (Edifice)**

**Détails :**

* Ajouter / modifier / supprimer un bâtiment
* Détails : type, adresse, ville, capacité
* Lier un bâtiment à un propriétaire
* Ajouter / modifier / supprimer des unités (BuildingHouse)

---

### **5. Gestion des Unités (BuildingHouse)**

**Détails :**

* Nombre de chambres, salles de bain, surface, étage
* Statut : disponible / occupée
* Affectation d’une unité à un contrat
* Historique de location pour chaque unité

---

### **6. Gestion des Contrats**

**Détails :**

* Créer / modifier / terminer un contrat
* Lier le contrat à un locataire et à une unité
* Type de contrat : mensuel, annuel, etc.
* Suivi du statut : actif, expiré, en attente
* Génération automatique de factures / invoices

---

### **7. Paiements**

**Détails :**

* Enregistrer les paiements de loyer
* Modes de paiement : Mobile Money, Stripe, Paypal, Visa
* Suivi du statut du paiement : payé, en attente, échoué
* Enregistrement du numéro de transaction / référence fournisseur
* Historique des paiements pour locataire et propriétaire

---

### **8. Factures / Invoices**

**Détails :**

* Génération automatique par contrat
* Statut : payé / impayé / en retard
* Lien vers les paiements correspondants
* Notifications et export PDF

---

### **9. Notifications & Alertes**

**Détails :**

* Paiement dû
* Paiement reçu
* Contrat expiré
* Nouveau bâtiment / nouvelle unité
* Alertes personnalisables pour locataires et propriétaires

---

### **10. Historique / Audit**

**Détails :**

* Journal des actions utilisateurs (paiements, contrats, bâtiments)
* Suivi des modifications
* Recherche et filtre par utilisateur, date, type d’action

---

### **11. Dashboard**

**Détails :**

* Vue globale pour Admin, Owner, Tenant
* Graphiques : paiements reçus, paiements en retard, contrats actifs
* Filtrage par période et par bâtiment

---

### **12. Multi-méthodes de paiement intégrées**

**Détails :**

* Intégration Mobile Money
* Stripe (cartes bancaires, Visa, Mastercard)
* Paypal
* Historique et rapports par méthode

---

### **13. Multilingue / Internationalisation**

**Détails :**

* Interface disponible en français et anglais
* Textes dynamiques via clés (window.__)
* Possibilité d’ajouter d’autres langues

---

### **14. Sécurité**

**Détails :**

* Hashing des mots de passe
* Gestion des rôles et permissions
* Protection des endpoints API
* Sécurisation des transactions financières

---

# **Diagramme de Gantt – Planning de développement**

Pour un **projet LOCMOBILE** sur 12 semaines (3 mois), voici un diagramme simplifié (par phase / features) :

| Semaine | Phase / Feature                                        |
| ------- | ------------------------------------------------------ |
| 1-2     | Authentification & Gestion des comptes                 |
| 2-3     | Gestion des Clients (Tenants) & Propriétaires (Owners) |
| 3-4     | Gestion des Bâtiments & Unités                         |
| 4-5     | Gestion des Contrats                                   |
| 5-6     | Paiements & Factures / Invoices                        |
| 6-7     | Notifications & Alertes                                |
| 7-8     | Historique / Audit                                     |
| 8-9     | Dashboard                                              |
| 9-10    | Multi-méthodes de paiement intégrées                   |
| 10-11   | Multilingue / Internationalisation                     |
| 11-12   | Sécurité, tests finaux, corrections bugs               |

> Optionnel : on peut représenter ce Gantt sous forme de **graphique visuel avec des barres horizontales** pour chaque feature.
