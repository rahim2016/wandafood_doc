# Spécifications Techniques — Fonctionnalité de Livraison de Repas WandaFood

| Champ | Détails |
|---|---|
| **Version du Document** | 1.0.0 |
| **Date** | 2026-03-31 |
| **Auteur** | rahim2016 |
| **Projet** | WandaFood — Fonctionnalité de Livraison de Repas |
| **Statut** | Brouillon |

---

## 1. Introduction

### 1.1 Objectif
Ce document définit les spécifications techniques pour le développement de la **Fonctionnalité de Livraison de Repas** au sein de la plateforme WandaFood. Il est destiné à guider les équipes de développement, d'assurance qualité et de produit à travers les exigences de conception, d'implémentation et d'intégration.

### 1.2 Contexte
WandaFood est une plateforme qui connecte les utilisateurs aux restaurants à proximité — permettant la découverte de menus, la réservation de tables et les commandes en ligne. La nouvelle fonctionnalité de livraison étend la plateforme en introduisant une couche de livreurs, permettant aux clients de recevoir leurs commandes à leur emplacement.

### 1.3 Périmètre
Cette fonctionnalité couvre :
- Une **Application Mobile pour Livreurs** (iOS et Android)
- Des extensions de l'**Application Client** existante
- Des extensions de l'**Application Marchand** existante
- Des extensions du **Tableau de Bord Administrateur**
- Des services **API Backend** supportant la logistique de livraison

---

## 2. Parties Prenantes et Acteurs

| Acteur | Description |
|---|---|
| **Client** | Utilisateur final qui passe une commande de repas et sélectionne l'option de livraison |
| **Marchand** | Propriétaire/exploitant de restaurant qui prépare la commande pour la collecte |
| **Livreur** | Chauffeur enregistré qui accepte et effectue les livraisons |
| **Administrateur** | Administrateur système qui gère les livreurs, les frais et les commandes |

---

## 3. Vue d'Ensemble de l'Architecture Système

### 3.1 Stack Technologique (Recommandé)

| Couche | Technologie |
|---|---|
| Applications Mobiles | Flutter (multiplateforme iOS et Android) ou React Native |
| API Backend | Node.js (Express) / Django REST Framework / Laravel |
| Temps Réel | WebSocket (Socket.io) ou Firebase Realtime DB |
| Base de Données | PostgreSQL (relationnel) + Redis (cache/sessions) |
| Notifications Push | Firebase Cloud Messaging (FCM) + Apple Push Notification Service (APNs) |
| Cartes et Géolocalisation | Google Maps SDK / Mapbox |
| Code QR | ZXing (Android) / CodeScanner (iOS) |
| Intégration Portefeuille MNO | API Orange Money, API MTN Mobile Money |
| Export de Fichiers | PDFKit/wkhtmltopdf et ExcelJS/openpyxl |
| Authentification | JWT avec rotation des tokens de rafraîchissement |
| Stockage | AWS S3 / Cloudinary (photos de profil) |

---

## 4. Modules Fonctionnels

### 4.1 Module 1 — Inscription et Gestion du Compte Livreur

#### 4.1.1 Processus d'Inscription
1. Le livreur télécharge l'application depuis le Google Play Store ou l'Apple App Store.
2. Le livreur crée un compte (email, téléphone, mot de passe, nom complet, photo de profil).
3. Le système attribue le rôle LIVREUR après une inscription réussie.
4. Le compte reste inactif jusqu'à son activation par un Administrateur.

#### 4.1.2 Règles de Commission

| Condition | Part Livreur | Part Système |
|---|---|---|
| Le livreur possède le véhicule de livraison | 80% | 20% |
| Le livreur ne possède pas le véhicule | 40% | 60% |

#### 4.1.3 Gestion du Profil
- Modifier le nom, le numéro de téléphone, la photo de profil
- Réinitialiser le mot de passe (via mot de passe actuel ou OTP par email)
- Associer/mettre à jour le Portefeuille MNO (Orange Money ou MTN MoMo)
- Supprimer le compte (suppression douce)

---

### 4.2 Module 2 — Cycle de Vie d'une Commande de Livraison

#### 4.2.1 Statuts de Commande

| Statut | Description |
|---|---|
| EN_ATTENTE | En attente d'acceptation par un livreur |
| EN_COURS | Acceptée par le livreur |
| TERMINEE | Livraison confirmée et clôturée |
| ANNULEE | Annulée par l'admin ou politique système |

#### 4.2.2 Processus d'Acceptation de Commande
1. Le livreur navigue vers Commandes > En Attente d'Acceptation.
2. Le livreur appuie sur une commande pour voir son résumé.
3. Le livreur appuie sur "Accepter la Commande".
4. Le système définit le statut à EN_COURS, enregistre le livreur_id et l'horodatage d'acceptation.
5. Les détails complets sont révélés (nom, téléphone et géolocalisation du client/marchand).
6. Notification push envoyée au client et au marchand.

#### 4.2.3 Processus de Confirmation de Livraison

**Option A — Scan du Code QR :**
1. Le livreur arrive chez le client.
2. Le livreur ouvre "Confirmer la Livraison" et active le scanner QR.
3. Le client présente le QR code depuis son application.
4. Le backend valide le jeton, définit le statut à TERMINEE et déclenche le règlement financier.

**Option B — Confirmation In-App par le Client :**
1. Le client appuie sur "Confirmer la Livraison" dans son application.
2. Le backend valide et met à jour le statut à TERMINEE.

---

### 4.3 Module 3 — Application Mobile Livreur

#### 4.3.1 Structure de Navigation

- Authentification (Connexion / Inscription)
- Onglet 1 : Accueil (Tableau de Bord)
  - Nombre total de commandes actives
  - Nombre total de commandes terminées
  - Gains totaux
  - Total des commissions gagnées
  - Liste des livraisons récentes (minimum 5 dernières terminées)
- Onglet 2 : Commandes
  - Sous-onglet : En Attente d'Acceptation
  - Sous-onglet : En Cours
  - Sous-onglet : Commandes Terminées
- Onglet 3 : Profil
  - Voir/Modifier le Profil
  - Paramètres Portefeuille MNO
  - Transférer les Commissions
  - Réinitialiser le Mot de Passe
  - Supprimer le Compte

#### 4.3.2 Tableau de Bord — Éléments d'Interface

| Élément UI | Position | Description |
|---|---|---|
| Nom et Logo de l'Application | En haut à gauche | Branding WandaFood |
| Icône de Profil | En haut à droite | Navigue vers l'onglet Profil |
| Cloche de Notifications | En haut à droite | Affiche le nombre de notifications non lues |
| Carte Commandes Actives | Corps | Nombre de commandes EN_COURS |
| Carte Commandes Terminées | Corps | Nombre de commandes TERMINÉES |
| Carte Total des Gains | Corps | Somme de toutes les commissions versées |
| Carte Total des Commissions | Corps | Solde disponible pour transfert |
| Liste des Livraisons Récentes | Corps (bas) | Minimum 5 dernières livraisons terminées |

#### 4.3.3 Écran de Détail de Commande

| Champ | Détail |
|---|---|
| ID Commande | Référence unique |
| Nom du Client | Nom complet |
| Téléphone du Client | Cliquable pour initier un appel natif |
| Localisation du Client | Cliquable pour ouvrir la carte avec un marqueur |
| Nom du Marchand | Nom complet / nom du restaurant |
| Téléphone du Marchand | Cliquable pour initier un appel natif |
| Localisation du Marchand | Cliquable pour ouvrir la carte avec un marqueur |
| Frais de Livraison | Montant |
| Statut de la Commande | Badge de statut actuel |
| Bouton d'Action | Confirmer la Livraison (scan QR ou confirmation client) |

---

### 4.4 Module 4 — Géolocalisation et Suivi en Temps Réel

- L'App Livreur diffuse les coordonnées GPS toutes les 5 secondes lors d'une livraison EN_COURS.
- L'App Client et l'App Marchand affichent la localisation en direct du livreur sur une carte intégrée.
- Mises à jour envoyées via WebSocket ou canal pub/sub en temps réel.
- Le suivi s'arrête automatiquement lorsque le statut passe à TERMINEE ou ANNULEE.
- Fonctionnalités carte : marqueur en temps réel, affichage de l'itinéraire, ETA, bouton d'appel livreur.

---

### 4.5 Module 5 — Système de Code QR

- Le backend génère un jeton QR unique (UUID ou signé HMAC) à la création de la commande.
- Le jeton est encodé en image QR affichée dans l'App Client.
- Le QR code n'est valide que pour sa commande spécifique.
- Le livreur scanne le QR code pour confirmer la livraison ; le backend valide et marque la commande TERMINEE.

---

### 4.6 Module 6 — Règlement Financier

#### 4.6.1 À la Complétion d'une Commande
- commission_livreur = frais_livraison x taux de commission livreur
- commission_systeme = frais_livraison x taux de commission système
- paiement_marchand = montant total commande moins frais plateforme système
- Les montants sont crédités aux grands livres respectifs et enregistrés pour audit.

#### 4.6.2 À l'Annulation d'une Commande
- La même logique de partage des frais s'applique.
- Les montants sont crédités au livreur, au système et au marchand en conséquence.

#### 4.6.3 Transfert de Commissions vers le Portefeuille MNO
- Le livreur initie le transfert depuis l'application en spécifiant le montant, le fournisseur (Orange Money ou MTN MoMo) et le numéro de portefeuille.
- Le backend valide le solde, appelle l'API MNO, déduit le montant en cas de succès et journalise la transaction.

---

### 4.7 Module 7 — Notifications Push

| Événement Déclencheur | Destinataires | Message |
|---|---|---|
| Nouvelle commande (EN_ATTENTE) | Livreurs disponibles | "Une nouvelle commande de livraison est disponible près de chez vous !" |
| Livreur accepte la commande | Client, Marchand | "Votre commande a été prise en charge par [Nom du Livreur]." |
| Livreur arrivé chez le marchand | Marchand | "Votre livreur est arrivé pour la collecte." |
| Commande TERMINÉE | Client, Marchand, Livreur | "Livraison effectuée avec succès." |
| Commande ANNULÉE | Client, Marchand, Livreur | "La commande de livraison a été annulée." |
| Transfert de commission réussi | Livreur | "Votre transfert de [montant] a été effectué avec succès." |

---

### 4.8 Module 8 — Extensions du Tableau de Bord Administrateur

#### 4.8.1 Gestion des Commandes de Livraison

| Fonctionnalité | Description |
|---|---|
| Voir toutes les commandes | Liste avec filtres par statut, plage de dates, livreur, marchand |
| Mettre à jour le statut | L'admin peut modifier le statut de toute commande non terminée |
| Exporter les commandes | Export en Excel (.xlsx) ou PDF |

#### 4.8.2 Gestion des Livreurs

| Fonctionnalité | Description |
|---|---|
| Voir la liste des livreurs | Avec statut, taux de commission, résumé des gains |
| Activer / Désactiver un livreur | Basculer le statut du compte |
| Supprimer un livreur | Suppression douce ; conserve les enregistrements historiques |
| Configurer le partage des frais | Via l'indicateur possede_vehicule pour appliquer les taux automatiquement |
| Voir les commissions d'un livreur | Total des commissions gagnées par livreur |

---

## 5. Résumé des Endpoints API

### 5.1 Auth et Profil Livreur

| Méthode | Endpoint | Description |
|---|---|---|
| POST | /api/auth/inscription | Inscription du livreur |
| POST | /api/auth/connexion | Connexion du livreur |
| GET | /api/livreur/profil | Obtenir le profil |
| PUT | /api/livreur/profil | Mettre à jour le profil |
| POST | /api/livreur/mot-de-passe/reinitialiser | Réinitialiser le mot de passe |
| DELETE | /api/livreur/compte | Supprimer le compte (suppression douce) |

### 5.2 Commandes de Livraison

| Méthode | Endpoint | Description |
|---|---|---|
| GET | /api/livraison/commandes?statut=EN_ATTENTE | Commandes en attente |
| GET | /api/livraison/commandes?statut=EN_COURS | Commandes en cours |
| GET | /api/livraison/commandes?statut=TERMINEE | Commandes terminées |
| GET | /api/livraison/commandes/{id} | Détails d'une commande |
| POST | /api/livraison/commandes/{id}/accepter | Accepter une commande |
| POST | /api/livraison/commandes/{id}/confirmer-qr | Confirmer via QR |
| POST | /api/livraison/commandes/{id}/confirmer-client | Confirmation côté client |

### 5.3 Géolocalisation

| Méthode | Endpoint | Description |
|---|---|---|
| WS | /ws/livreur/localisation | Diffusion de la localisation du livreur |
| WS | /ws/commande/{id}/suivi | Suivi par le client ou le marchand |

### 5.4 Portefeuille et Finance

| Méthode | Endpoint | Description |
|---|---|---|
| GET | /api/livreur/portefeuille | Solde et transactions |
| POST | /api/livreur/portefeuille/transfert | Transfert vers le portefeuille MNO |

### 5.5 Administration

| Méthode | Endpoint | Description |
|---|---|---|
| GET | /api/admin/livraison/commandes | Toutes les commandes de livraison |
| PUT | /api/admin/livraison/commandes/{id}/statut | Mise à jour du statut |
| GET | /api/admin/livraison/commandes/export | Export PDF ou Excel |
| GET | /api/admin/livreurs | Liste de tous les livreurs |
| PUT | /api/admin/livreurs/{id} | Mettre à jour un livreur |
| DELETE | /api/admin/livreurs/{id} | Supprimer un livreur |
| GET | /api/admin/livreurs/{id}/commissions | Commissions d'un livreur |

---

## 6. Exigences de Sécurité

| Exigence | Détail |
|---|---|
| Authentification | JWT — tokens d'accès 15 min + tokens de rafraîchissement 7 jours |
| Autorisation | RBAC : CLIENT, MARCHAND, LIVREUR, ADMIN |
| Code QR | Jetons HMAC-signés à usage unique |
| HTTPS | Toutes les communications API doivent utiliser TLS 1.2+ |
| Masquage du téléphone | Numéros masqués jusqu'à l'acceptation de la commande |
| Confidentialité des données | Localisation purgée/anonymisée après complétion de la livraison |
| Portefeuille MNO | Ré-authentification requise pour les transferts |

---

## 7. Exigences Non-Fonctionnelles

| Exigence | Cible |
|---|---|
| Temps de Réponse API | 300 ms ou moins pour le 95e percentile |
| Latence de Localisation en Temps Réel | 5 secondes ou moins de bout en bout |
| Disponibilité de l'Application | 99,9% de temps de fonctionnement |
| Livreurs Simultanés (initial) | Jusqu'à 500 livreurs actifs simultanément |
| Délai de Livraison des Notifications Push | 10 secondes ou moins |
| Plateformes | iOS 14+ et Android 8.0+ |

---

## 8. Hors Périmètre (v1.0)

- Attribution de plusieurs livreurs à une seule commande
- Système de notation et d'avis des livreurs
- Algorithme automatisé de correspondance et de dispatch des livreurs
- Chat intégré entre le livreur, le client et le marchand
- Tarification dynamique pour les frais de livraison
- Support multilingue et localisation
- Analyses et rapports graphiques des gains des livreurs

---

## 9. Questions Ouvertes et Hypothèses

| # | Question / Hypothèse |
|---|---|
| 1 | Hypothèse : L'application WandaFood existante dispose d'un système de commandes fonctionnel avec des références commande_id. |
| 2 | Ouvert : Quelle est la politique d'annulation — des frais sont-ils facturés si le livreur a déjà accepté la commande ? |
| 3 | Ouvert : Le suivi de localisation du livreur est-il optionnel ou obligatoire lors d'une livraison en cours ? |
| 4 | Ouvert : Le livreur doit-il pouvoir rejeter une commande déjà acceptée ? |
| 5 | Hypothèse : Un seul livreur peut accepter une commande donnée (premier arrivé, premier servi). |
| 6 | Ouvert : Quels pays ou régions seront ciblés en premier pour l'intégration MNO ? |
| 7 | Ouvert : Y a-t-il un montant maximum par transfert vers les portefeuilles MNO ? |

---

## 10. Historique des Révisions

| Version | Date | Auteur | Modifications |
|---|---|---|---|
| 1.0.0 | 2026-03-31 | rahim2016 | Brouillon initial |