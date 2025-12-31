# AMQP Messaging System

Architecture microservices avec communication asynchrone via RabbitMQ et messagerie JSON.

## Description

Projet refactorisé et personnalisé. Système de messagerie basé sur Spring Boot permettant l'envoi et la réception de messages via RabbitMQ avec sérialisation JSON.

## Stack Technique

- Spring Boot 3.4.1
- RabbitMQ 3-management
- MySQL 8.0
- Spring AMQP
- Jackson (JSON)
- Docker Compose
- Maven
- Java 17

## Architecture

- **amqp-message-sender** - Microservice émetteur de messages
- Communication asynchrone via RabbitMQ
- Sérialisation JSON des messages

## Prérequis

- Java 17 ou supérieur
- Maven 3.6 ou supérieur
- Docker et Docker Compose

## Installation

### 1. Démarrer l'infrastructure

```bash
docker-compose up -d
```

Cette commande démarre :
- RabbitMQ sur le port 5672 (AMQP) et 15672 (Management UI)
- MySQL sur le port 3306

### 2. Compiler le projet

```bash
cd amqp-message-sender
mvn clean install
```

### 3. Lancer l'application

```bash
mvn spring-boot:run
```

L'application sera accessible sur le port 8081.

## Utilisation

### Envoyer un message

```bash
POST http://localhost:8081/api/produce
Content-Type: application/json

{
  "userId": "user123",
  "userName": "John Doe",
  "messageContent": "Hello RabbitMQ"
}
```

### Vérifier l'état du service

```bash
GET http://localhost:8081/api/health
```

## Configuration RabbitMQ

Configuration dans `application.yml` :

- **Exchange** : `user.exchange`
- **Queue** : `user.queue`
- **Routing Key** : `user.routingkey`

## Accès Management RabbitMQ

- URL : http://localhost:15672
- Utilisateur : `guest`
- Mot de passe : `guest`

## Auteur

Fadoua Ougas
