# TP-26-Microservice-observable-r-silient-avec-MySQL-

# TP 26 : Microservices Observables & Résilients

## 📋 Vue d'ensemble

Ce projet démontre une architecture microservices robuste avec deux services :
- **book-service** : Gestion de livres avec stock (3 instances)
- **pricing-service** : Service de tarification avec simulation de panne

L'objectif est d'illustrer les concepts clés des microservices modernes : observabilité, résilience, gestion de la concurrence et déploiement containerisé.

## 🎯 Objectifs pédagogiques

### Ce que vous apprendrez :
- **Observabilité** : Utilisation de Spring Boot Actuator pour le monitoring
- **Résilience** : Patterns Circuit Breaker et Fallback avec Resilience4j
- **Gestion de configuration** : Profiles Spring pour différents environnements
- **Orchestration** : Stratégies d'attente et health checks dans Docker
- **Cohérence des données** : Gestion de la concurrence en multi-instances
- **Persistance** : Volume Docker pour la conservation des données

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Docker Compose Stack                    │
├─────────────┬──────────────┬──────────────┬─────────────────┤
│   MySQL     │  Pricing     │  Book-Svc 1  │  Book-Svc 2     │
│   (1 inst)  │  (1 inst)    │  (port 8081) │  (port 8083)    │
├─────────────┼──────────────┼──────────────┼─────────────────┤
│  Volume     │              │  Book-Svc 3  │                 │
│  persisté   │              │  (port 8084) │                 │
└─────────────┴──────────────┴──────────────┴─────────────────┘
```

## 🚀 Fonctionnalités principales

### Book Service
- CRUD complet pour la gestion de livres
- Gestion du stock avec verrous de base de données
- Appel résilient au pricing-service
- 3 instances pour démontrer le scaling horizontal

### Pricing Service
- Génération de prix aléatoires
- Mode panne simulée pour tester la résilience
- Endpoints Actuator pour le monitoring

### Résilience intégrée
- Circuit Breaker : Protège contre les pannes en cascade
- Fallback : Valeurs par défaut quand un service est indisponible
- Retry : Tentatives automatiques sur échecs temporaires

## 📁 Structure du projet

```
tp26-microservices/
├── book-service/          # Service de gestion des livres
│   ├── src/main/java/    # Code source Java
│   ├── src/main/resources/config/
│   │   ├── application-dev.yml    # Configuration développement (H2)
│   │   └── application-prod.yml   # Configuration production (MySQL)
│   └── Dockerfile
├── pricing-service/       # Service de tarification
│   └── src/main/java/
├── docker-compose.yml     # Orchestration des containers
└── README.md
```

## 🔧 Technologies utilisées

- **Spring Boot** : Framework principal
- **Spring Data JPA** : Persistance des données
- **Resilience4j** : Patterns de résilience
- **Spring Boot Actuator** : Observabilité
- **MySQL** : Base de données de production
- **H2** : Base de données en mémoire (dev)
- **Docker & Docker Compose** : Containerisation et orchestration
- **JUnit & Mockito** : Tests

## 🎮 Scénarios de démonstration

### 1. Données partagées
Création d'un livre via une instance et lecture via les autres instances pour démontrer l'utilisation d'une base de données commune.

### 2. Cohérence du stock
Emprunts simultanés sur différentes instances pour montrer la gestion de la concurrence avec des verrous de base de données.

### 3. Résilience aux pannes
Arrêt du pricing-service et démonstration du fallback automatique.

### 4. Persistance des données
Redémarrage complet du stack avec conservation des données grâce aux volumes Docker.

## 🛠️ Configuration par environnement

### Développement (profile `dev`)
- Base H2 en mémoire
- Auto-création du schéma
- Logs SQL activés

### Production (profile `prod`)
- MySQL avec volume persisté
- Optimisations de performance
- Configuration pour Docker

## 📊 Observabilité

Chaque service expose :
- **/actuator/health** : État général du service
- **/actuator/health/readiness** : Prêt à recevoir du trafic
- **/actuator/health/liveness** : L'application fonctionne-t-elle ?
- **/actuator/metrics** : Métriques de performance
- **/actuator/prometheus** : Métriques au format Prometheus

## 🔒 Gestion de la concurrence

En environnement multi-instances :
- **Verrous pessimistes** pour les opérations critiques
- **Version optimistic** pour éviter les conflits
- **Transactions** pour garantir l'intégrité des données

## 🚨 Points d'attention pédagogiques

1. **Les profiles Spring** permettent d'adapter la configuration à l'environnement
2. **Actuator** est essentiel pour le monitoring et l'orchestration
3. **Les wait strategies** évitent les problèmes de démarrage
4. **En multi-instances**, les verrous JVM sont inefficaces → utiliser des verrous DB
5. **Les fallbacks** maintiennent la disponibilité même lors de pannes externes

## 📈 Avantages démontrés

- **Haute disponibilité** : Multi-instances + résilience
- **Observabilité** : Monitoring complet
- **Maintenabilité** : Configuration externalisée
- **Portabilité** : Tout fonctionne dans Docker
- **Robustesse** : Gestion élégante des pannes

## 🎓 Compétences acquises

À la fin de ce TP, vous serez capable de :
- Concevoir des microservices résilients
- Configurer l'observabilité avec Actuator
- Gérer la concurrence en multi-instances
- Orchestrer des services avec Docker Compose
- Implémenter des patterns de résilience
- Séparer proprement les configurations par environnement

Ce projet sert de référence pour la construction de microservices professionnels, robustes et observables dans des environnements de production.

## Auteur

Réalisé par : Ettouyjer yasmine

Encadré par : Pr.Mohamed Lechgar.
