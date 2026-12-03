# Muwaasala - Application de Gestion du Transport Scolaire à Djibouti

## Description du projet
Muwaasala est une application web centralisée conçue pour moderniser et fiabiliser la gestion du transport scolaire à Djibouti. Le service permet de suivre les élèves, les véhicules, les chauffeurs et les itinéraires en temps réel.

## Objectifs
* Centralisation : Gérer de façon unifiée les élèves, les parents, les véhicules, les chauffeurs, les itinéraires et les horaires.
* Sécurité et Contrôle : Affecter chaque élève à son itinéraire tout en contrôlant automatiquement la capacité maximale des véhicules.
* Suivi en temps réel : Permettre aux parents de suivre la position des bus sur une carte interactive et de recevoir des notifications.
* Tableaux de bord dédiés : Offrir des espaces adaptés à chaque rôle (Administrateur, Parent, Chauffeur, Financier).

## Présentation de l’équipe
Projet réalisé dans le cadre de la Licence 3 Informatique à l'Université de Djibouti (Faculté des Sciences) :
* Deksan Osman Guelleh – Cheffe de projet & Développeuse
* Fardouza Bouh Robleh – Développeuse & Documentaliste
* Fatouma Moussa Houssein – Conceptrice de données & Développeuse
* Fadoumo Dayib Moussa – Développeuse Back-end & Sécurité
* Encadrant / Sponsor : Dr. Moubarek Barre Hassan

## Technologies utilisées
* Langages : PHP, HTML5, CSS3, JavaScript
* Base de données : MySQL (via WAMP / phpMyAdmin)
* Cartographie : Leaflet.js / OpenStreetMap
* Graphiques & Interface : Chart.js, Framework CSS personnalisé
* Déploiement : Git / GitHub, InfinityFree (HTTPS)

## Fonctionnalités par Espace
* Administrateur : Gestion complète (CRUD) des utilisateurs, des véhicules, des itinéraires, validation des préinscriptions et tableau de bord global.
* Parent : Consultation de l'emploi du temps, suivi GPS du bus en direct, notifications et gestion des factures.
* Chauffeur : Consultation des feuilles de route, de la liste des élèves et partage de position GPS automatisé.
* Financier : Émission des factures, suivi des paiements, des reçus et des impayés.

## Structure du projet
* admin_dash.php, parent_dash.php, chauffeur_dash.php, financier_dash.php : Tableaux de bord.
* connexion.php / securite.php : Authentification et sécurité (hachage des mots de passe).
* suivi_bus.php & envoyer_position.php : Gestion de la géolocalisation.
* preinscription.php : Gestion des nouvelles inscriptions.

## Tests et Validation
Le projet intègre un cahier de recette rigoureux couvrant les tests unitaires, d'intégration, de sécurité (protection contre les injections SQL et les failles CSRF) et de géolocalisation, avec un taux de réussite supérieur à 90%.

## Licence et Remerciements
Projet académique développé pour l'Université de Djibouti. Remerciements particuliers à notre encadrant Dr. Moubarek Barre Hassan ainsi qu'à toute l'équipe pédagogique de la Faculté des Sciences.
