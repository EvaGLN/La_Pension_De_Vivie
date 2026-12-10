# La Pension de Vivie - Rapport Phase 1

Projet Portfolio Holberton School France - Formation d'équipe, brainstorming et définition du MVP.

Auteure : Eva Galiano  
Cliente : Virginie Prudhomme

---

## Sommaire

0. [Formation de l'équipe et définition des rôles](#0-formation-de-léquipe-et-définition-des-rôles)
1. [Brainstorming et évaluation des idées](#1-brainstorming-et-évaluation-des-idées)
2. [Décision et affinage du MVP](#2-décision-et-affinage-du-mvp)
3. [Résumé du MVP](#3-résumé-du-mvp)

---

## 0. Formation de l'équipe et définition des rôles

### 0.1 Vue d'ensemble de l'équipe

Le projet est réalisé en **solo**. J'assure les rôles de cheffe de projet et de développeuse fullstack.  
Virginie et les futurs utilisateurs sont des parties prenantes.


### 0.2 Profil

En reconversion professionnelle après plus de 10 ans d'expérience dans la supply chain aéronautique, aux postes d'administratrice des ventes, d'approvisionneuse et de gestionnaire de la planification.  
Ce contexte demande de l'adaptabilité, de la rigueur, de l'éthique, ainsi que la compréhension et la satisfaction du besoin client.  

Je suis la formation de développeur fullstack chez Holberton School depuis juin 2026. J'y ai appris les bases de la programmation et, entre autres, les langages C, Python, HTML, CSS, JavaScript, SQL, NoSQL.


### 0.3 Normes de communication, de collaboration et de décision

J'ai proposé l'organisation suivante à Virginie :

- **Point hebdomadaire** de 30 minutes, en visio ou par téléphone, suivi d'un **résumé écrit par email**. Le créneau est à définir ensemble. Virginie ayant une activité principale en parallèle, les échanges sont courts, à des moments fixes mais réguliers.
- **WhatsApp** pour les échanges entre deux points. Les écrits sont préférés, les vocaux sont possibles s'ils sont clairs et concis. L'envoi d'images pour illustrer les attentes est apprécié.
- **Disponibilité** : nous pouvons nous écrire à tout moment, mais nous montrer raisonnablement réactives de 8h00 à 18h00 du lundi au vendredi. En dehors de ces plages, c'est à convenance, par respect de la vie privée et du droit à la déconnexion.
- **Décisions** : je suis décisionnaire de toute la partie technique. Virginie indique ce qu'elle souhaite voir sur son site et valide les contenus et les fonctionnalités.
- **Outil de suivi** : GitHub.


### 0.4 Rôles techniques et justification

Comme je mène ce projet seule sur le développement, je cumule tous les rôles techniques :

| Rôle | Contenu | Justification |
|---|---|---|
| Backend | Fonctionnement en arrière-plan : comptes, réservations, paiement, envoi d'emails | Flask et Python sont au cœur de mes acquis |
| Frontend | Interface utilisateur, site responsive ordinateur et téléphone | HTML, CSS et JavaScript sont bien assimilés |
| Base de données | Gestion des données clients, chiens et réservations | Données structurées, adaptées à MySQL |
| Design / UI | Maquette sur Figma | Le site doit être simple d'usage et attrayant |
| Déploiement | Mise en ligne chez l'hébergeur choisi par Virginie sur mon conseil | Responsabilité technique unique |


### 0.5 Parties prenantes

| Partie prenante | Rôle | Impact |
|---|---|---|
| Virginie Prudhomme | Cliente, exprime les besoins et valide | Fort : définit le contenu et les fonctionnalités |
| Futurs utilisateurs (propriétaires canins) | Utilisent et testent le site | Fort : le site doit répondre à leurs usages |
| Staff Holberton | Évalue l'avancement et la pertinence des outils, conseille | Fort : validation du projet |
| Jury RNCP | Évalue le projet pour l'examen | Fort : validation des exigences du référentiel |
| Stripe | Prestataire de paiement en ligne (acomptes) | Moyen : facilite la validation des réservations |
| Hébergeur | Héberge le site et fournit la messagerie email | Moyen : disponibilité du site |
| Élevage de la Planque | Pension animale qui accompagne Virginie dans son projet | Faible : pas d'intervention directe sur le site |

---

## 1. Brainstorming et évaluation des idées

### 1.1 Idées explorées

| # | Idée | Description | Statut |
|---|---|---|---|
| 1 | Site vitrine simple | Demande initiale de Virginie : site de présentation, sans comptes utilisateurs | Dépassée : Virginie souhaitait aussi simplifier ses tâches administratives |
| 2 | **Site vitrine éditable avec espace client et back-office** | Présentation de la pension, comptes clients, réservations avec acompte en ligne, back-office de gestion | **Retenue** |
| 3 | E-commerce de boîtes mystères personnalisables | Le client choisit le thème et le modèle de sa boîte, lance un tirage de 3 propositions et en choisit une. Il garde le choix de ce qu'il achète tout en conservant la surprise des modèles et couleurs | Mise de côté : lancement du business impossible dans l'immédiat, et volonté de garder une chronologie dans ce qui est développé |
| 4 | Plateforme d'échange, don, achat et vente de goodies de fast-food | Place de marché spécialisée pour les collectionneurs, face au manque de spécialisation des sites généralistes (Leboncoin, Vinted), frustrants et chronophages | Mise de côté : le projet de Virginie s'est présenté |

### 1.2 Raison de la priorité donnée au projet de Virginie

Ce projet permet de se mettre en conditions réelles d'un vrai projet avec une relation client : se mettre à la place du client, comprendre son besoin et y répondre au mieux.  
Il permet aussi de valider le RNCP 5 DWWM.

### 1.3 Critères d'évaluation

1. **Faisabilité** : réalisable seule dans les délais.
2. **Impact** : utilité pour les utilisateurs finaux.
3. **Adéquation technique** : correspondance avec les technologies apprises.
4. **Scalabilité** : possibilité de faire évoluer le projet.
5. **Client réel** : existence d'un vrai client et d'un besoin à comprendre.
6. **RNCP DWWM** : capacité à valider le titre.

### 1.4 Classement

| Rang | Idée | Faisabilité | Impact | Adéquation technique | Scalabilité | Client réel | RNCP DWWM | **Total /30** |
|---|---|---|---|---|---|---|---|---|
| 1 | Site éditable avec espace clients et back-office | 4 | 5 | 5 | 3 | 5 | 5 | **27** |
| 2 | Plateforme de goodies de fast-food | 4 | 5 | 5 | 4 | 1 | 5 | **24** |
| 3 | E-commerce de boîtes mystères | 4 | 5 | 5 | 3 | 1 | 5 | **23** |
| 4 | Site vitrine simple | 5 | 3 | 4 | 2 | 5 | 2 | **21** |

---

## 2. Décision et affinage du MVP

### 2.1 Idée retenue et contexte

Le site de **La Pension de Vivie** : une pension canine de 9 boxes individuels et d'un espace de vie commun, ouverte aux propriétaires canins, les week-ends et pendant les vacances scolaires, à Nohic, au nord de Toulouse. Ouverture espérée de la pension pour Noël 2026.

### 2.2 Le problème

- **Visibilité** : Virginie souhaite augmenter sa visibilité et son attractivité en ligne.
- **Administratif** : elle souhaite se simplifier la gestion administrative (réservations, informations clients et chiens, acomptes, gestion du carnet d'entrées et de sorties).  
Elle n'est pas fermée à l'ajout de fonctionnalités qui l'y aident. L'espace clients et le back-office sont une proposition qui répond à ce besoin.

### 2.3 La solution

- **Pour Virginie** : une vitrine qui la rend visible, la présentation de la pension, l'accès à l'historique des réservations, la liste de ses clients et de leurs chiens et la personnalisation du site depuis un back-office.
- **Pour les clients** : un compte où ils renseignent leurs informations une seule fois (avec mises à jour possibles), réservent, règlent l'acompte en ligne et consultent leur historique.
- **Pour tous** : un formulaire de contact disponible sur la vitrine.

### 2.4 Public cible

Des propriétaires canins qui cherchent un moyen de garde pour les vacances et les week-ends, dans un rayon d'environ 1 heure de route maximum. Le site doit être simple d'usage et attrayant par son design.

### 2.5 Type d'application

**Application web responsive**, compatible ordinateur et téléphone. En vacances, les clients n'ont généralement que leur téléphone. Le site se compose de trois parties :
- le **site vitrine** (tout public) ;
- l'**espace clients** (sur inscription) ;
- le **back-office** (administratrice, privé).

### 2.6 Pourquoi cette idée plutôt que les autres

- Elle obtient le meilleur score du classement (27/30).
- Elle répond à un besoin réel, exprimé par une vraie cliente.
- Elle permet de mettre en pratique une bonne partie des technologies apprises durant la formation.
- Elle permet de vivre une relation client complète et de valider le RNCP DWWM.
- Les autres idées sont simplement reportées : pas de client ni de calendrier de lancement immédiat.

### 2.7 Fonctionnalités clés et objectifs SMART

| # | Fonctionnalité | Objectif SMART |
|---|---|---|
| 1 | **Site vitrine** | Mettre en ligne, entre le 15 et le 31 janvier 2027, un site responsive de présentation (pension, photos et vidéos, tarifs, horaires, adresse, formulaire de contact, avis, CGV et mentions légales, réseaux sociaux), validé par Virginie après ses retours |
| 2 | **Espace client** | D'ici le 15 mars 2027, permettre à un client de créer un compte, d'enregistrer ses chiens, de réserver ou annuler, de régler l'acompte en ligne via Stripe et de consulter l'historique de ses réservations. Mots de passe hachés avec Argon2. Envoi de photos par Virginie aux propriétaires, avec suppression automatique après un délai à définir (fonctionnalité additionnelle, sous réserve de l'accord de Virginie) |
| 3 | **Back-office** | D'ici le 15 mars 2027, permettre à Virginie de gérer le planning (périodes de réservation, nombre de boxes ouverts, réservations passées, en cours et à venir), de consulter la liste des propriétaires et des chiens (modification, suppression) et de personnaliser le site (photos, couleurs, textes, tarifs, horaires) |

### 2.8 Échéancier prévisionnel

Les dates dépendent des contenus fournis par Virginie et de la qualité des échanges.

| Période | Étape |
|---|---|
| Jusqu'au 18 décembre 2026 | Cadrage : validation de la charte et de l'arborescence, transmission des informations pour la vitrine, choix de l'hébergeur et du nom de domaine par Virginie |
| 4 au 15 janvier 2027 | Développement de la vitrine |
| 16 au 31 janvier 2027 | Rendu de la vitrine, retours de Virginie, corrections, mise en ligne |
| Février 2027 | Développement de l'espace client et du back-office |
| 1 au 15 mars 2027 | Rendu du site complet, tests avec Virginie, corrections, mise en ligne |

### 2.9 Périmètre

**In-scope**
- Site vitrine tout public (responsive).
- Espace client : compte, chiens, réservations, acompte en ligne, historique.
- Back-office : planning, clients et chiens, personnalisation du site.
- Envoi de photos aux propriétaires avec suppression automatique (sous réserve de l'accord de Virginie).

**Out-of-scope**
- Paiement du solde en ligne (à décider avec Virginie).
- Application mobile native : le site responsive suffit pour une petite pension.
- Stockage durable des photos.

### 2.10 Risques et solutions

| Risque | Solution |
|---|---|
| Travail seule sur un périmètre large, avec échéances fixes | Livrer par étapes (vitrine d'abord), suivre les tâches sur GitHub, point hebdomadaire avec Virginie |
| Intégration de Stripe, nouveau pour moi | Utiliser le mode test de Stripe, prévoir du temps d'apprentissage, traiter les acomptes en fin de développement |
| Données personnelles et photos | Collecter le minimum d'informations (RGPD), supprimer les photos après un délai, HTTPS |
| Demandes de Virginie qui évoluent | Valider chaque besoin lors du point hebdomadaire, noter les changements dans le compte rendu écrit, renvoyer le surplus à une phase ultérieure |
| Sécurité des données (mots de passe, injections) | Hachage Argon2, requêtes SQL paramétrées, validation des entrées, protection CSRF |

### 2.11 Points ouverts avec Virginie

- Les réservations sont-elles validées automatiquement ou manuellement ?
- Les données de santé des chiens sont-elles saisies par les propriétaires et/ou fournies par photo du carnet de santé ?
- Le paiement du solde se fait-il en ligne ou hors site ?
- Que devient l'acompte en cas d'annulation (système de paliers) ?
- Les avis sont-ils recueillis sur le site (livre d'or) ou récupérés depuis Google ?
- Un suivi des soins aux pensionnaires est-il souhaité dans le back-office ? Cette fonction ne fait pas partie du périmètre actuel.
- Validation de la proposition de communication (point hebdomadaire, WhatsApp, horaires).
- Délai de disponibilité des photos avant suppression.

---

## 3. Résumé du MVP

**Problème** : Virginie ouvre une pension canine de 9 boxes en parallèle de son emploi. Elle a besoin de visibilité et d'attractivité en ligne et d'un moyen de simplifier sa gestion administrative.

**Solution** : un site web responsive en trois parties : une vitrine publique, un espace clients (comptes, chiens, réservations, acompte en ligne, historique) et un back-office (planning, clients, personnalisation du site). La vitrine est livrée entre le 15 et le 31 janvier 2027, le site complet au 15 mars 2027.

**Justification** : cette idée obtient le meilleur classement (27/30), répond au besoin d'une vraie cliente, permet de mettre en pratique une bonne partie des technologies apprises en formation et permet de valider le RNCP 5 DWWM.

**Impact potentiel** :
- pour Virginie : une présence en ligne, du temps gagné sur l'administratif, un historique centralisé de ses clients et réservations ;
- pour les propriétaires : une réservation simple depuis leur téléphone, des informations saisies une seule fois, et la possibilité de recevoir des photos de leur chien ;
- pour moi : l'expérience complète d'un projet réel avec une relation client.