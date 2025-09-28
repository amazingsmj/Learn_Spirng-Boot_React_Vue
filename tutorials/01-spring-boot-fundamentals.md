# Tutoriel 1 : Spring Boot - Les Fondamentaux

## Table des matières
1. [Introduction à Spring Boot](#introduction)
2. [Architecture Spring Boot](#architecture)
3. [Configuration et Auto-configuration](#configuration)
4. [Annotations essentielles](#annotations)
5. [Structure d'un projet Spring Boot](#structure)
6. [Exercices pratiques](#exercices)

## Introduction à Spring Boot {#introduction}

### Qu'est-ce que Spring Boot ?

Spring Boot est un framework qui simplifie le développement d'applications Spring en fournissant :
- **Auto-configuration** : Configuration automatique basée sur les dépendances
- **Starter dependencies** : Dépendances pré-configurées pour des fonctionnalités communes
- **Embedded servers** : Serveurs intégrés (Tomcat, Jetty, Undertow)
- **Production-ready features** : Monitoring, métriques, health checks

### Avantages de Spring Boot

1. **Développement rapide** : Moins de configuration XML/Java
2. **Convention over Configuration** : Sensible par défaut
3. **Microservices ready** : Parfait pour l'architecture microservices
4. **Production ready** : Monitoring et métriques intégrés

## Architecture Spring Boot {#architecture}

### Composants principaux

```
┌─────────────────────────────────────────┐
│              Spring Boot App             │
├─────────────────────────────────────────┤
│  Controllers (REST API)                 │
├─────────────────────────────────────────┤
│  Services (Business Logic)              │
├─────────────────────────────────────────┤
│  Repositories (Data Access)             │
├─────────────────────────────────────────┤
│  Entities/Models (Data)                 │
├─────────────────────────────────────────┤
│  Configuration (Security, Database)     │
└─────────────────────────────────────────┘
```

### Analyse de votre projet

Dans votre projet `RecipeDemoApplication`, nous avons :

1. **Point d'entrée** : `RecipeDemoApplication.java`
2. **Modèles** : `User.java`, `Recipe.java`
3. **Contrôleurs** : `AuthController.java`, `RecipeController.java`
4. **Configuration** : `SecurityConfig.java`, `JwtUtils.java`
5. **Repositories** : `UserRepository.java`, `RecipeRepository.java`

## Configuration et Auto-configuration {#configuration}

### Fichier application.yml

```yaml
spring:
  application:
    name: recipe-demo
  datasource:
    url: jdbc:mysql://localhost:3306/${spring.application.name}
    username: db_username
    password: db_password
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate.ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true
```

### Explication des propriétés

- `spring.application.name` : Nom de l'application
- `spring.datasource.*` : Configuration de la base de données
- `spring.jpa.*` : Configuration JPA/Hibernate
- `logging.level.*` : Niveaux de log
- `app.*` : Propriétés personnalisées

### Auto-configuration en action

Spring Boot détecte automatiquement :
- La présence de `spring-boot-starter-data-jpa` → Configure JPA
- La présence de `spring-boot-starter-security` → Configure la sécurité
- La présence de `mysql-connector-j` → Configure MySQL

## Annotations essentielles {#annotations}

### Annotations de base

```java
@SpringBootApplication  // Point d'entrée de l'application
@RestController         // Contrôleur REST
@RequestMapping        // Mapping des URLs
@GetMapping           // Méthode GET
@PostMapping          // Méthode POST
@RequestBody          // Corps de la requête
@RequestParam         // Paramètres de requête
```

### Annotations JPA

```java
@Entity               // Entité JPA
@Table(name = "users") // Nom de la table
@Id                   // Clé primaire
@GeneratedValue       // Génération automatique
@Column               // Colonne de base de données
```

### Annotations Spring Security

```java
@EnableWebSecurity    // Active la sécurité web
@Configuration        // Classe de configuration
@Bean                 // Définit un bean Spring
```

## Structure d'un projet Spring Boot {#structure}

### Analyse de votre structure

```
src/main/java/com/cwa/recipedemo/
├── RecipeDemoApplication.java     # Point d'entrée
├── configuration/                 # Configuration
│   ├── SecurityConfig.java       # Sécurité
│   ├── JwtUtils.java            # Utilitaires JWT
│   └── OpenApiConfig.java       # Documentation API
├── controller/                   # Contrôleurs REST
│   ├── AuthController.java      # Authentification
│   └── RecipeController.java   # Gestion des recettes
├── model/                        # Modèles de données
│   ├── User.java                # Utilisateur
│   └── Recipe.java              # Recette
├── repository/                   # Accès aux données
│   ├── UserRepository.java      # Repository utilisateur
│   └── RecipeRepository.java    # Repository recette
├── service/                      # Logique métier
│   └── CustomUserDetailsService.java
├── filter/                       # Filtres
│   ├── JwtFilter.java           # Filtre JWT
│   └── CustomCorsFilter.java    # Filtre CORS
└── exception/                    # Gestion d'erreurs
    ├── ApiErrorResponse.java    # Réponse d'erreur
    └── GlobalExceptionHandler.java
```

### Bonnes pratiques de structure

1. **Séparation des responsabilités** : Chaque package a un rôle précis
2. **Nommage cohérent** : Suffixes explicites (Controller, Service, Repository)
3. **Configuration centralisée** : Toute la config dans le package configuration
4. **Gestion d'erreurs** : Exception handling centralisé

## Exercices pratiques {#exercices}

### Exercice 1 : Comprendre l'auto-configuration

1. **Supprimez temporairement** la dépendance `spring-boot-starter-data-jpa` du `pom.xml`
2. **Relancez l'application** et observez les erreurs
3. **Remettez la dépendance** et relancez

**Question** : Que se passe-t-il et pourquoi ?

### Exercice 2 : Analyser les logs de démarrage

1. **Lancez l'application** avec `mvn spring-boot:run`
2. **Observez les logs** de démarrage
3. **Identifiez** les auto-configurations activées

**Éléments à identifier** :
- Configuration de la base de données
- Configuration de la sécurité
- Configuration JPA/Hibernate
- Configuration du serveur embarqué

### Exercice 3 : Modifier la configuration

1. **Changez le port** de l'application dans `application.yml`
2. **Modifiez le niveau de log** pour voir plus de détails
3. **Ajoutez une propriété personnalisée**

```yaml
# Ajoutez dans application.yml
server:
  port: 8080

logging:
  level:
    com.cwa.recipedemo: DEBUG

app:
  custom-property: "Ma valeur personnalisée"
```

### Exercice 4 : Comprendre les profiles

1. **Créez un fichier** `application-dev.yml`
2. **Ajoutez des configurations** spécifiques au développement
3. **Activez le profile** avec `--spring.profiles.active=dev`

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/recipe_demo_dev
  jpa:
    show-sql: true
    hibernate.ddl-auto: create-drop

logging:
  level:
    org.springframework.web: DEBUG
```

## Points clés à retenir

1. **Spring Boot = Spring + Auto-configuration**
2. **Convention over Configuration** : Moins de config, plus de productivité
3. **Structure claire** : Packages bien organisés
4. **Configuration externalisée** : application.yml
5. **Profiles** : Environnements multiples

## Prochaines étapes

Dans le prochain tutoriel, nous approfondirons :
- **Spring Security** et l'authentification JWT
- **JPA/Hibernate** et la gestion des données
- **API REST** et les bonnes pratiques
- **Gestion d'erreurs** et la validation

---

**Note** : Ce tutoriel se base sur votre projet existant. Chaque concept est illustré avec des exemples concrets de votre code.
