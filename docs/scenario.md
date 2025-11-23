# **LOCMOBILE – User Scenarios**

---

## **1. Scénario : Inscription et connexion**

**Acteurs :**

* Tenant (Client)
* Owner (BuildingClient)
* Admin

**Étapes :**

1. L’utilisateur arrive sur la page d’inscription.
2. Remplit ses informations (nom, email, mot de passe, rôle).
3. Soumet le formulaire.
4. L’utilisateur reçoit un email de confirmation (optionnel).
5. L’utilisateur se connecte avec son email et mot de passe.

**Résultat attendu :**

* L’utilisateur est authentifié et redirigé vers son dashboard selon son rôle.

---

## **2. Scénario : Création d’un bâtiment (propriétaire)**

**Acteurs :**

* Owner (BuildingClient)

**Étapes :**

1. Le propriétaire se connecte.
2. Accède à “Mes bâtiments”.
3. Clique sur “Ajouter un bâtiment”.
4. Remplit les informations : type, adresse, ville, capacité.
5. Soumet le formulaire.

**Résultat attendu :**

* Nouveau bâtiment créé et visible dans la liste du propriétaire.
* Possibilité d’ajouter des unités (BuildingHouse) à ce bâtiment.

---

## **3. Scénario : Ajout d’unités dans un bâtiment**

**Acteurs :**

* Owner

**Étapes :**

1. Propriétaire sélectionne un bâtiment existant.
2. Clique sur “Ajouter une unité”.
3. Remplit les informations : nombre de chambres, salles de bain, surface, étage, statut.
4. Soumet le formulaire.

**Résultat attendu :**

* L’unité est ajoutée au bâtiment.
* Elle peut être assignée à un contrat pour un locataire.

---

## **4. Scénario : Création d’un contrat locatif**

**Acteurs :**

* Admin
* Owner

**Étapes :**

1. Sélectionner le locataire (Client) et l’unité disponible.
2. Remplir les informations du contrat : dates de début et fin, montant, type.
3. Soumettre le contrat.

**Résultat attendu :**

* Le contrat est actif ou en attente.
* Le locataire peut le consulter dans son dashboard.
* Le système génère automatiquement des factures/invoices.

---

## **5. Scénario : Paiement du loyer**

**Acteurs :**

* Tenant (Client)

**Étapes :**

1. Le locataire se connecte et consulte ses factures.
2. Choisit une facture à payer.
3. Sélectionne le mode de paiement : Mobile Money, Stripe, Paypal, Visa, etc.
4. Confirme le paiement.
5. Le système enregistre la transaction et met à jour le statut de la facture et du contrat.

**Résultat attendu :**

* Paiement enregistré avec succès.
* Statut du paiement mis à jour sur le dashboard du locataire et du propriétaire.
* Notification envoyée aux deux parties.

---

## **6. Scénario : Historique et notifications**

**Acteurs :**

* Tenant (Client)
* Owner
* Admin

**Étapes :**

1. L’utilisateur accède à son dashboard.
2. Consulte l’historique des paiements et contrats.
3. Reçoit les notifications : paiement dû, contrat expiré, nouveau bâtiment ajouté, etc.

**Résultat attendu :**

* L’utilisateur voit clairement l’historique et l’état de ses actions.
* Les notifications push ou email sont envoyées correctement.

---

## **7. Scénario : Gestion des propriétaires et utilisateurs (Admin)**

**Acteurs :**

* Admin

**Étapes :**

1. Se connecte au dashboard admin.
2. Peut créer/modifier/supprimer des utilisateurs (Tenant ou Owner).
3. Peut attribuer des rôles et gérer les permissions.

**Résultat attendu :**

* Tous les utilisateurs et rôles sont correctement gérés.
* L’accès aux données est sécurisé selon le rôle.
