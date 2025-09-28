# Tutoriel 2 : Spring Security et JWT - Authentification et Autorisation

## Table des matières
1. [Introduction à Spring Security](#introduction)
2. [Architecture de sécurité](#architecture)
3. [JWT (JSON Web Tokens)](#jwt)
4. [Configuration de sécurité](#configuration)
5. [Implémentation JWT](#implementation)
6. [Filtres et intercepteurs](#filters)
7. [Exercices pratiques](#exercices)

## Introduction à Spring Security {#introduction}

### Qu'est-ce que Spring Security ?

Spring Security est le framework de sécurité standard pour les applications Spring. Il fournit :
- **Authentification** : Qui êtes-vous ?
- **Autorisation** : Que pouvez-vous faire ?
- **Protection CSRF** : Protection contre les attaques Cross-Site Request Forgery
- **Session Management** : Gestion des sessions
- **Password Encoding** : Chiffrement des mots de passe

### Concepts clés

1. **Authentication** : Processus de vérification de l'identité
2. **Authorization** : Processus de contrôle d'accès
3. **Principal** : L'utilisateur authentifié
4. **GrantedAuthority** : Permissions accordées à l'utilisateur
5. **SecurityContext** : Contexte de sécurité de l'utilisateur

## Architecture de sécurité {#architecture}

### Flux d'authentification dans votre projet

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Spring Boot   │    │   Database      │
│   (React)       │    │   Backend       │    │   (MySQL)       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │ 1. POST /login         │                       │
         ├──────────────────────►│                       │
         │                       │ 2. Validate user      │
         │                       ├──────────────────────►│
         │                       │ 3. User data         │
         │                       │◄──────────────────────┤
         │ 4. JWT Token          │                       │
         │◄──────────────────────┤                       │
         │                       │                       │
         │ 5. Store token        │                       │
         │    in localStorage    │                       │
         │                       │                       │
         │ 6. Include token      │                       │
         │    in requests        │                       │
         ├──────────────────────►│                       │
         │                       │ 7. Validate JWT       │
         │                       │                       │
         │ 8. Authorized         │                       │
         │    response           │                       │
         │◄──────────────────────┤                       │
```

### Analyse de votre SecurityConfig

```java
@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .cors(Customizer.withDefaults())           // CORS activé
                .csrf(AbstractHttpConfigurer::disable)     // CSRF désactivé pour API
                .authorizeHttpRequests(auth ->
                        auth.requestMatchers("/api/auth/*").permitAll()  // Auth publique
                                .requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()  // Swagger public
                                .anyRequest().authenticated())            // Tout le reste nécessite auth
                .addFilterBefore(new JwtFilter(...), UsernamePasswordAuthenticationFilter.class)
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .build();
    }
}
```

## JWT (JSON Web Tokens) {#jwt}

### Qu'est-ce que JWT ?

JWT est un standard pour transmettre des informations de manière sécurisée entre parties. Un JWT se compose de trois parties :

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Structure** :
- **Header** : Algorithme et type de token
- **Payload** : Données (claims)
- **Signature** : Vérification d'intégrité

### Avantages de JWT

1. **Stateless** : Pas de session côté serveur
2. **Scalable** : Facile à distribuer
3. **Self-contained** : Toutes les infos dans le token
4. **Cross-domain** : Fonctionne entre domaines

### Analyse de votre JwtUtils

```java
@Component
public class JwtUtils {
    
    @Value("${app.secret-key}")
    private String secretKey;
    
    @Value("${app.expiration-time}")
    private Long expirationTime;
    
    public String generateToken(String username) {
        return Jwts.builder()
                .setSubject(username)                    // Sujet (username)
                .setIssuedAt(new Date())               // Date d'émission
                .setExpiration(new Date(System.currentTimeMillis() + expirationTime))  // Expiration
                .signWith(getSigningKey(), SignatureAlgorithm.HS256)  // Signature
                .compact();
    }
    
    public boolean validateToken(String token) {
        try {
            Jwts.parserBuilder()
                    .setSigningKey(getSigningKey())
                    .build()
                    .parseClaimsJws(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }
}
```

## Configuration de sécurité {#configuration}

### Configuration des endpoints

```java
.authorizeHttpRequests(auth ->
    auth.requestMatchers("/api/auth/*").permitAll()           // Authentification publique
        .requestMatchers("/swagger-ui/**").permitAll()        // Documentation publique
        .requestMatchers("/v3/api-docs/**").permitAll()       // API docs publique
        .anyRequest().authenticated()                         // Tout le reste protégé
)
```

### Configuration CORS

```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration configuration = new CorsConfiguration();
    configuration.setAllowedOriginPatterns(Arrays.asList("*"));
    configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    configuration.setAllowedHeaders(Arrays.asList("*"));
    configuration.setAllowCredentials(true);
    
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", configuration);
    return source;
}
```

### Configuration du password encoder

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

## Implémentation JWT {#implementation}

### Processus d'authentification

1. **Login** : L'utilisateur envoie username/password
2. **Validation** : Vérification des credentials
3. **Token generation** : Création du JWT
4. **Response** : Retour du token au client

### Analyse de votre AuthController

```java
@PostMapping("/login")
public ResponseEntity<?> login(@RequestBody UserRequest user) {
    try {
        // 1. Authentification Spring Security
        Authentication authentication = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(user.username(), user.password())
        );
        
        if (authentication.isAuthenticated()) {
            // 2. Génération du token JWT
            Map<String, Object> authData = new HashMap<>();
            authData.put("token", jwtUtils.generateToken(user.username()));
            authData.put("type", "Bearer");
            return ResponseEntity.ok(authData);
        }
        
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body("Invalid username or password");
    } catch (AuthenticationException e) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body("Invalid username or password");
    }
}
```

### Processus d'autorisation

1. **Token extraction** : Extraction du token de la requête
2. **Token validation** : Vérification de la signature et expiration
3. **User details** : Récupération des détails utilisateur
4. **Security context** : Mise à jour du contexte de sécurité

## Filtres et intercepteurs {#filters}

### JwtFilter - Analyse détaillée

```java
@Component
public class JwtFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                  HttpServletResponse response, 
                                  FilterChain filterChain) throws ServletException, IOException {
        
        // 1. Extraction du token
        String token = extractTokenFromRequest(request);
        
        if (token != null && jwtUtils.validateToken(token)) {
            // 2. Extraction du username
            String username = jwtUtils.extractUsername(token);
            
            // 3. Chargement des détails utilisateur
            UserDetails userDetails = customUserDetailsService.loadUserByUsername(username);
            
            // 4. Création de l'authentication
            UsernamePasswordAuthenticationToken authentication = 
                new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
            
            // 5. Mise à jour du SecurityContext
            SecurityContextHolder.getContext().setAuthentication(authentication);
        }
        
        filterChain.doFilter(request, response);
    }
    
    private String extractTokenFromRequest(HttpServletRequest request) {
        String bearerToken = request.getHeader("Authorization");
        if (bearerToken != null && bearerToken.startsWith("Bearer ")) {
            return bearerToken.substring(7);
        }
        return null;
    }
}
```

### Ordre des filtres

```
Request → CORS Filter → JWT Filter → UsernamePasswordAuthenticationFilter → Controller
```

## Exercices pratiques {#exercices}

### Exercice 1 : Comprendre le flux d'authentification

1. **Lancez l'application** et observez les logs
2. **Faites une requête** POST vers `/api/auth/login` avec Postman
3. **Analysez la réponse** et le token JWT

**Requête Postman** :
```json
POST https://localhost:8443/api/auth/login
Content-Type: application/json

{
    "username": "testuser",
    "password": "testpass"
}
```

### Exercice 2 : Tester la validation JWT

1. **Copiez le token** de la réponse précédente
2. **Faites une requête** vers `/api/recipes` avec le token
3. **Observez** comment le filtre valide le token

**Requête avec token** :
```
GET https://localhost:8443/api/recipes
Authorization: Bearer YOUR_JWT_TOKEN
```

### Exercice 3 : Modifier la configuration de sécurité

1. **Ajoutez un endpoint** public pour la santé de l'application
2. **Modifiez la configuration** pour permettre l'accès

```java
.authorizeHttpRequests(auth ->
    auth.requestMatchers("/api/auth/*").permitAll()
        .requestMatchers("/health").permitAll()  // Nouveau endpoint public
        .anyRequest().authenticated()
)
```

### Exercice 4 : Ajouter des rôles

1. **Modifiez l'entité User** pour supporter plusieurs rôles
2. **Mettez à jour la configuration** pour gérer les rôles
3. **Testez** l'accès basé sur les rôles

```java
// Dans SecurityConfig
.authorizeHttpRequests(auth ->
    auth.requestMatchers("/api/admin/**").hasRole("ADMIN")
        .requestMatchers("/api/user/**").hasAnyRole("USER", "ADMIN")
        .anyRequest().authenticated()
)
```

### Exercice 5 : Gestion des erreurs de sécurité

1. **Créez un handler** pour les erreurs d'authentification
2. **Testez** avec un token invalide
3. **Observez** la réponse d'erreur

```java
@Component
public class JwtAuthenticationEntryPoint implements AuthenticationEntryPoint {
    
    @Override
    public void commence(HttpServletRequest request, 
                        HttpServletResponse response, 
                        AuthenticationException authException) throws IOException {
        response.setContentType("application/json");
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        response.getWriter().write("{\"error\":\"Unauthorized\",\"message\":\"Invalid token\"}");
    }
}
```

## Points clés à retenir

1. **Spring Security** = Authentification + Autorisation
2. **JWT** = Token stateless et sécurisé
3. **Filtres** = Traitement des requêtes avant les contrôleurs
4. **Configuration** = Définition des règles d'accès
5. **Sécurité en profondeur** = Plusieurs couches de protection

## Bonnes pratiques

1. **Toujours utiliser HTTPS** en production
2. **Raccourcir la durée de vie** des tokens
3. **Implémenter le refresh token** pour les sessions longues
4. **Logger les tentatives d'authentification** pour la sécurité
5. **Valider les inputs** côté serveur

## Prochaines étapes

Dans le prochain tutoriel, nous approfondirons :
- **JPA/Hibernate** et la gestion des données
- **Repositories** et les requêtes personnalisées
- **Validation** et la gestion d'erreurs
- **API REST** et les bonnes pratiques

---

**Note** : Ce tutoriel se base sur votre implémentation existante. Chaque concept est illustré avec votre code réel.
