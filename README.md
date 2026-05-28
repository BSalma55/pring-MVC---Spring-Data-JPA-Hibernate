# 🛒 Gestion des Produits : Application Web JEE avec Spring Boot

Une application web complète de gestion de produits développée avec **Spring Boot**, **Spring Data JPA**, **Hibernate**, **Thymeleaf** et **Spring Security**.

---

## 📋 Table des Matières

- [Aperçu du Projet](#aperçu-du-projet)
- [Technologies Utilisées](#technologies-utilisées)
- [Architecture du Projet](#architecture-du-projet)
- [Prérequis](#prérequis)
- [Installation et Configuration](#installation-et-configuration)
- [Structure du Projet](#structure-du-projet)
- [Étapes de Développement](#étapes-de-développement)
  - [1. Création du Projet Spring Boot](#1-création-du-projet-spring-boot)
  - [2. Entité JPA Product](#2-entité-jpa-product)
  - [3. Repository Spring Data](#3-repository-spring-data)
  - [4. Test de la Couche DAO](#4-test-de-la-couche-dao)
  - [5. Désactivation de Spring Security (temporaire)](#5-désactivation-de-spring-security-temporaire)
  - [6. Contrôleur MVC et Vues Thymeleaf](#6-contrôleur-mvc-et-vues-thymeleaf)
  - [7. Sécurisation avec Spring Security](#7-sécurisation-avec-spring-security)
  - [8. Fonctionnalités Supplémentaires](#8-fonctionnalités-supplémentaires)
- [Configuration Base de Données](#configuration-base-de-données)
- [Fonctionnalités](#fonctionnalités)
- [Captures d'Écran](#captures-décran)
- [Contribuer](#contribuer)

---

## 📖 Aperçu du Projet

Cette application permet de gérer un catalogue de produits avec les opérations CRUD complètes, une recherche dynamique, une authentification sécurisée et une interface responsive basée sur Bootstrap.

---

## 🛠️ Technologies Utilisées

| Technologie | Version | Rôle |
|---|---|---|
| Java | 17+ | Langage principal |
| Spring Boot | 3.x | Framework principal |
| Spring MVC | 3.x | Couche Web / Contrôleurs |
| Spring Data JPA | 3.x | Accès aux données |
| Hibernate | 6.x | ORM (via Spring Data JPA) |
| Thymeleaf | 3.x | Moteur de templates HTML |
| Spring Security | 6.x | Authentification & Autorisation |
| Spring Validation | 3.x | Validation des formulaires |
| H2 Database | 2.x | Base de données en mémoire (dev) |
| MySQL | 8.x | Base de données de production |
| Lombok | 1.18+ | Réduction du code boilerplate |
| Bootstrap | 5.x | Framework CSS |
| Thymeleaf Layout Dialect | 3.x | Templates partagés |
| Maven | 3.8+ | Gestionnaire de dépendances |

---

## 🏗️ Architecture du Projet

L'application suit une architecture **MVC en couches** :

```
┌─────────────────────────────────────────────┐
│              COUCHE PRÉSENTATION             │
│         (Thymeleaf + Bootstrap)              │
├─────────────────────────────────────────────┤
│              COUCHE CONTRÔLEUR              │
│           (Spring MVC Controllers)           │
├─────────────────────────────────────────────┤
│              COUCHE SERVICE                  │
│           (Business Logic)                   │
├─────────────────────────────────────────────┤
│              COUCHE DAO / REPOSITORY         │
│          (Spring Data JPA Repositories)      │
├─────────────────────────────────────────────┤
│              COUCHE DONNÉES                  │
│           (H2 / MySQL + Hibernate)           │
└─────────────────────────────────────────────┘
```

---

## ✅ Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- **JDK 17** ou supérieur → [Télécharger](https://adoptium.net/)
- **Maven 3.8+** → [Télécharger](https://maven.apache.org/download.cgi)
- **MySQL 8.x** (optionnel, H2 en mémoire par défaut) → [Télécharger](https://dev.mysql.com/downloads/)
- **IntelliJ IDEA** ou **Eclipse** ou **VS Code**
- **Git** → [Télécharger](https://git-scm.com/)

---

## 🚀 Installation et Configuration

### 1. Cloner le dépôt

```bash
git clone https://github.com/votre-username/gestion-produits.git
cd gestion-produits
```

### 2. Choisir le profil de base de données

**Option A — H2 (en mémoire, par défaut, aucune configuration requise) :**

```bash
mvn spring-boot:run
```

**Option B — MySQL (production) :**

Créer la base de données MySQL :

```sql
CREATE DATABASE gestion_produits;
CREATE USER 'spring_user'@'localhost' IDENTIFIED BY 'votre_mot_de_passe';
GRANT ALL PRIVILEGES ON gestion_produits.* TO 'spring_user'@'localhost';
FLUSH PRIVILEGES;
```

Modifier `src/main/resources/application.properties` :

```properties
# Commenter le profil H2 et activer MySQL
spring.profiles.active=mysql
```

Ou directement dans `application-mysql.properties` :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/gestion_produits?useSSL=false&serverTimezone=UTC
spring.datasource.username=spring_user
spring.datasource.password=votre_mot_de_passe
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 3. Lancer l'application

```bash
mvn spring-boot:run
```

### 4. Accéder à l'application

- **Application** : [http://localhost:8080](http://localhost:8080)
- **Console H2** (mode dev) : [http://localhost:8080/h2-console](http://localhost:8080/h2-console)

### 5. Identifiants par défaut

| Rôle | Nom d'utilisateur | Mot de passe |
|---|---|---|
| ADMIN | `admin` | `1234` |
| USER | `user1` | `1234` |
| USER | `user2` | `1234` |

---

## 📁 Structure du Projet

```
gestion-produits/
├── src/
│   ├── main/
│   │   ├── java/com/example/produits/
│   │   │   ├── GestionProduitsApplication.java   ← Point d'entrée
│   │   │   ├── entities/
│   │   │   │   └── Product.java                  ← Entité JPA
│   │   │   ├── repositories/
│   │   │   │   └── ProductRepository.java        ← Spring Data JPA
│   │   │   ├── services/
│   │   │   │   ├── ProductService.java           ← Interface service
│   │   │   │   └── ProductServiceImpl.java       ← Implémentation
│   │   │   ├── web/
│   │   │   │   └── ProductController.java        ← Contrôleur MVC
│   │   │   └── security/
│   │   │       └── SecurityConfig.java           ← Config Spring Security
│   │   └── resources/
│   │       ├── templates/
│   │       │   ├── layout/
│   │       │   │   └── template.html             ← Template de base Bootstrap
│   │       │   ├── products/
│   │       │   │   ├── list.html                 ← Liste des produits
│   │       │   │   ├── form.html                 ← Formulaire ajout/édition
│   │       │   │   └── search.html               ← Résultats de recherche
│   │       │   ├── login.html                    ← Page de connexion
│   │       │   └── notAuthorized.html            ← Page 403
│   │       ├── static/
│   │       │   ├── css/
│   │       │   └── images/
│   │       ├── application.properties            ← Config par défaut (H2)
│   │       └── application-mysql.properties      ← Config MySQL
├── pom.xml
└── README.md
```

---

## 📝 Étapes de Développement

### 1. Création du Projet Spring Boot

Générer le projet via [Spring Initializr](https://start.spring.io/) avec ces dépendances :

```xml
<dependencies>
    <!-- Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Thymeleaf -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-thymeleaf</artifactId>
    </dependency>

    <!-- Thymeleaf Layout Dialect -->
    <dependency>
        <groupId>nz.net.ultraq.thymeleaf</groupId>
        <artifactId>thymeleaf-layout-dialect</artifactId>
    </dependency>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Spring Security -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- Thymeleaf + Spring Security -->
    <dependency>
        <groupId>org.thymeleaf.extras</groupId>
        <artifactId>thymeleaf-extras-springsecurity6</artifactId>
    </dependency>

    <!-- Validation -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>

    <!-- H2 (développement) -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- MySQL (production) -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Tests -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

### 2. Entité JPA Product

```java
// src/main/java/com/example/produits/entities/Product.java

@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank(message = "Le nom est obligatoire")
    @Size(min = 3, max = 50, message = "Le nom doit contenir entre 3 et 50 caractères")
    private String name;

    @NotNull(message = "Le prix est obligatoire")
    @DecimalMin(value = "0.0", inclusive = false, message = "Le prix doit être supérieur à 0")
    private double price;

    @NotNull(message = "La quantité est obligatoire")
    @Min(value = 0, message = "La quantité ne peut pas être négative")
    private int quantity;
}
```

---

### 3. Repository Spring Data

```java
// src/main/java/com/example/produits/repositories/ProductRepository.java

@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {

    // Recherche par nom (insensible à la casse)
    Page<Product> findByNameContainsIgnoreCase(String keyword, Pageable pageable);

    // Recherche par nom et prix minimum
    List<Product> findByNameContainsIgnoreCaseAndPriceGreaterThan(String name, double price);
}
```

---

### 4. Test de la Couche DAO

```java
// src/test/java/com/example/produits/ProductRepositoryTest.java

@SpringBootTest
class ProductRepositoryTest {

    @Autowired
    private ProductRepository productRepository;

    @BeforeEach
    void setUp() {
        productRepository.saveAll(List.of(
            Product.builder().name("Laptop").price(12000).quantity(5).build(),
            Product.builder().name("Phone").price(5000).quantity(10).build(),
            Product.builder().name("Tablet").price(7000).quantity(3).build()
        ));
    }

    @Test
    void testFindAll() {
        List<Product> products = productRepository.findAll();
        assertThat(products).isNotEmpty();
        assertThat(products.size()).isGreaterThanOrEqualTo(3);
    }

    @Test
    void testFindByName() {
        Page<Product> result = productRepository
            .findByNameContainsIgnoreCase("lap", Pageable.ofSize(5));
        assertThat(result.getTotalElements()).isGreaterThan(0);
    }

    @Test
    void testSaveProduct() {
        Product product = Product.builder()
            .name("Monitor")
            .price(3500)
            .quantity(8)
            .build();
        Product saved = productRepository.save(product);
        assertThat(saved.getId()).isNotNull();
    }

    @Test
    void testDeleteProduct() {
        Product product = productRepository.findAll().get(0);
        productRepository.deleteById(product.getId());
        assertThat(productRepository.findById(product.getId())).isEmpty();
    }
}
```

---

### 5. Désactivation de Spring Security (temporaire)

Pour tester les vues avant d'implémenter la sécurité, ajouter dans `application.properties` :

```properties
# Désactiver temporairement Spring Security
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration
```

> ⚠️ **Important** : Retirer cette ligne avant d'implémenter Spring Security à l'étape 7.

---

### 6. Contrôleur MVC et Vues Thymeleaf

**Contrôleur principal :**

```java
// src/main/java/com/example/produits/web/ProductController.java

@Controller
@RequestMapping("/products")
@AllArgsConstructor
public class ProductController {

    private final ProductRepository productRepository;

    // ── Liste avec pagination et recherche ──────────────────────────────
    @GetMapping
    public String listProducts(
            Model model,
            @RequestParam(defaultValue = "") String keyword,
            @RequestParam(defaultValue = "0")  int page,
            @RequestParam(defaultValue = "5")  int size) {

        Page<Product> pageProducts = productRepository
            .findByNameContainsIgnoreCase(keyword, PageRequest.of(page, size));

        model.addAttribute("products",    pageProducts.getContent());
        model.addAttribute("pages",       new int[pageProducts.getTotalPages()]);
        model.addAttribute("currentPage", page);
        model.addAttribute("keyword",     keyword);
        return "products/list";
    }

    // ── Formulaire d'ajout ──────────────────────────────────────────────
    @GetMapping("/new")
    public String newProductForm(Model model) {
        model.addAttribute("product", new Product());
        return "products/form";
    }

    // ── Sauvegarde (ajout ou mise à jour) ───────────────────────────────
    @PostMapping("/save")
    public String saveProduct(
            @Valid @ModelAttribute Product product,
            BindingResult result,
            Model model) {

        if (result.hasErrors()) {
            return "products/form";
        }
        productRepository.save(product);
        return "redirect:/products";
    }

    // ── Formulaire d'édition ─────────────────────────────────────────────
    @GetMapping("/edit/{id}")
    public String editProductForm(@PathVariable Long id, Model model) {
        Product product = productRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Produit introuvable : " + id));
        model.addAttribute("product", product);
        return "products/form";
    }

    // ── Suppression ──────────────────────────────────────────────────────
    @GetMapping("/delete/{id}")
    public String deleteProduct(
            @PathVariable Long id,
            @RequestParam(defaultValue = "") String keyword,
            @RequestParam(defaultValue = "0") int page) {
        productRepository.deleteById(id);
        return "redirect:/products?page=" + page + "&keyword=" + keyword;
    }
}
```

**Template de base (Thymeleaf Layout + Bootstrap) :**

```html
<!-- src/main/resources/templates/layout/template.html -->
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title layout:title-pattern="$CONTENT_TITLE - Gestion Produits">Gestion Produits</title>
    <link rel="stylesheet"
          href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
    <link rel="stylesheet"
          href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.0/font/bootstrap-icons.css">
</head>
<body>

<!-- ── Navbar ─────────────────────────────────────────── -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">
        <a class="navbar-brand" th:href="@{/products}">
            <i class="bi bi-shop"></i> GestionProduits
        </a>
        <div class="navbar-nav ms-auto">
            <span class="nav-item nav-link text-white" sec:authorize="isAuthenticated()">
                <i class="bi bi-person-circle"></i>
                <span sec:authentication="name"></span>
            </span>
            <a class="nav-link text-warning" th:href="@{/logout}"
               sec:authorize="isAuthenticated()">
                <i class="bi bi-box-arrow-right"></i> Déconnexion
            </a>
        </div>
    </div>
</nav>

<!-- ── Contenu Principal ───────────────────────────────── -->
<div class="container mt-4">
    <div layout:fragment="content">
        <!-- Le contenu de chaque page est inséré ici -->
    </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

**Vue liste des produits :**

```html
<!-- src/main/resources/templates/products/list.html -->
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security"
      layout:decorate="~{layout/template}">
<head><title>Liste des Produits</title></head>
<body>
<div layout:fragment="content">

    <div class="d-flex justify-content-between align-items-center mb-3">
        <h2><i class="bi bi-box-seam"></i> Produits</h2>
        <a th:href="@{/products/new}" class="btn btn-success" sec:authorize="hasRole('ADMIN')">
            <i class="bi bi-plus-lg"></i> Nouveau Produit
        </a>
    </div>

    <!-- Barre de recherche -->
    <form th:action="@{/products}" method="get" class="row g-2 mb-4">
        <div class="col-md-8">
            <input type="text" name="keyword" th:value="${keyword}"
                   class="form-control" placeholder="Rechercher un produit...">
        </div>
        <div class="col-md-2">
            <button type="submit" class="btn btn-primary w-100">
                <i class="bi bi-search"></i> Rechercher
            </button>
        </div>
        <div class="col-md-2">
            <a th:href="@{/products}" class="btn btn-outline-secondary w-100">
                <i class="bi bi-arrow-counterclockwise"></i> Réinitialiser
            </a>
        </div>
    </form>

    <!-- Tableau des produits -->
    <div class="table-responsive">
        <table class="table table-striped table-hover align-middle">
            <thead class="table-dark">
                <tr>
                    <th>#</th>
                    <th>Nom</th>
                    <th>Prix (MAD)</th>
                    <th>Quantité</th>
                    <th sec:authorize="hasRole('ADMIN')">Actions</th>
                </tr>
            </thead>
            <tbody>
                <tr th:if="${#lists.isEmpty(products)}">
                    <td colspan="5" class="text-center text-muted">Aucun produit trouvé.</td>
                </tr>
                <tr th:each="product : ${products}">
                    <td th:text="${product.id}"></td>
                    <td th:text="${product.name}"></td>
                    <td th:text="${#numbers.formatDecimal(product.price, 1, 2)}"></td>
                    <td>
                        <span th:classappend="${product.quantity < 5} ? 'badge bg-danger' : 'badge bg-success'"
                              th:text="${product.quantity}"></span>
                    </td>
                    <td sec:authorize="hasRole('ADMIN')">
                        <a th:href="@{/products/edit/{id}(id=${product.id})}"
                           class="btn btn-sm btn-warning me-1">
                            <i class="bi bi-pencil"></i>
                        </a>
                        <a th:href="@{/products/delete/{id}(id=${product.id}, page=${currentPage}, keyword=${keyword})}"
                           class="btn btn-sm btn-danger"
                           onclick="return confirm('Confirmer la suppression ?')">
                            <i class="bi bi-trash"></i>
                        </a>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>

    <!-- Pagination -->
    <nav th:if="${pages.length > 1}">
        <ul class="pagination justify-content-center">
            <li class="page-item" th:each="p, status : ${pages}"
                th:classappend="${status.index == currentPage} ? 'active'">
                <a class="page-link"
                   th:href="@{/products(page=${status.index}, keyword=${keyword})}"
                   th:text="${status.index + 1}"></a>
            </li>
        </ul>
    </nav>

</div>
</body>
</html>
```

---

### 7. Sécurisation avec Spring Security

```java
// src/main/java/com/example/produits/security/SecurityConfig.java

@Configuration
@EnableWebSecurity
@AllArgsConstructor
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/products")
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout")
                .permitAll()
            )
            .exceptionHandling(ex -> ex
                .accessDeniedPage("/notAuthorized")
            )
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/login", "/webjars/**", "/h2-console/**").permitAll()
                .requestMatchers("/products/delete/**", "/products/new", "/products/save",
                                 "/products/edit/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            );

        return http.build();
    }

    @Bean
    public UserDetailsService userDetailsService(PasswordEncoder encoder) {
        UserDetails admin = User.builder()
            .username("admin")
            .password(encoder.encode("1234"))
            .roles("ADMIN", "USER")
            .build();

        UserDetails user1 = User.builder()
            .username("user1")
            .password(encoder.encode("1234"))
            .roles("USER")
            .build();

        UserDetails user2 = User.builder()
            .username("user2")
            .password(encoder.encode("1234"))
            .roles("USER")
            .build();

        return new InMemoryUserDetailsManager(admin, user1, user2);
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

> 💡 **Pour une sécurité avec base de données**, remplacer `InMemoryUserDetailsManager` par un `UserDetailsService` personnalisé qui charge les utilisateurs depuis MySQL/H2.

---

### 8. Fonctionnalités Supplémentaires

#### 🔍 Recherche avec Pagination

La recherche est intégrée au contrôleur principal via `findByNameContainsIgnoreCase` avec support de la pagination Spring Data.

#### ✏️ Édition et Mise à Jour

Le formulaire d'ajout est réutilisé pour l'édition : si le produit possède un `id`, Hibernate fait un `UPDATE` ; sinon, il fait un `INSERT`.

```html
<!-- src/main/resources/templates/products/form.html -->
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      layout:decorate="~{layout/template}">
<head><title th:text="${product.id == null} ? 'Nouveau Produit' : 'Éditer Produit'"></title></head>
<body>
<div layout:fragment="content">

    <div class="card shadow-sm" style="max-width: 600px; margin: 0 auto;">
        <div class="card-header bg-primary text-white">
            <h4 class="mb-0">
                <i class="bi" th:classappend="${product.id == null} ? 'bi-plus-square' : 'bi-pencil-square'"></i>
                <span th:text="${product.id == null} ? ' Nouveau Produit' : ' Modifier le Produit'"></span>
            </h4>
        </div>
        <div class="card-body">
            <form th:action="@{/products/save}" th:object="${product}" method="post">
                <input type="hidden" th:field="*{id}">

                <div class="mb-3">
                    <label class="form-label fw-bold">Nom du produit</label>
                    <input type="text" th:field="*{name}"
                           th:classappend="${#fields.hasErrors('name')} ? 'is-invalid'"
                           class="form-control" placeholder="Ex: Laptop Dell XPS">
                    <div class="invalid-feedback" th:errors="*{name}"></div>
                </div>

                <div class="mb-3">
                    <label class="form-label fw-bold">Prix (MAD)</label>
                    <input type="number" step="0.01" th:field="*{price}"
                           th:classappend="${#fields.hasErrors('price')} ? 'is-invalid'"
                           class="form-control" placeholder="Ex: 9999.99">
                    <div class="invalid-feedback" th:errors="*{price}"></div>
                </div>

                <div class="mb-3">
                    <label class="form-label fw-bold">Quantité en stock</label>
                    <input type="number" th:field="*{quantity}"
                           th:classappend="${#fields.hasErrors('quantity')} ? 'is-invalid'"
                           class="form-control" placeholder="Ex: 10">
                    <div class="invalid-feedback" th:errors="*{quantity}"></div>
                </div>

                <div class="d-flex gap-2">
                    <button type="submit" class="btn btn-primary">
                        <i class="bi bi-check-lg"></i> Enregistrer
                    </button>
                    <a th:href="@{/products}" class="btn btn-outline-secondary">
                        <i class="bi bi-arrow-left"></i> Annuler
                    </a>
                </div>
            </form>
        </div>
    </div>

</div>
</body>
</html>
```

#### 🔔 Alertes de Stock Faible

Un badge coloré s'affiche automatiquement dans la liste :
- **Rouge** si la quantité est inférieure à 5
- **Vert** si la quantité est suffisante

#### 📄 Pagination Intelligente

La pagination conserve le mot-clé de recherche lors du changement de page, grâce aux paramètres `keyword` et `page` passés dans les URLs.

---

## ⚙️ Configuration Base de Données

### H2 (mode développement — par défaut)

```properties
# src/main/resources/application.properties

spring.datasource.url=jdbc:h2:mem:productsdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# Initialisation des données de test
spring.sql.init.mode=always
```

### MySQL (production)

```properties
# src/main/resources/application-mysql.properties

spring.datasource.url=jdbc:mysql://localhost:3306/gestion_produits?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
spring.datasource.username=spring_user
spring.datasource.password=votre_mot_de_passe
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
```

---

## ✨ Fonctionnalités

| Fonctionnalité | Disponible | Rôle requis |
|---|:---:|---|
| Voir la liste des produits | ✅ | USER / ADMIN |
| Rechercher des produits | ✅ | USER / ADMIN |
| Pagination des résultats | ✅ | USER / ADMIN |
| Ajouter un produit | ✅ | ADMIN |
| Modifier un produit | ✅ | ADMIN |
| Supprimer un produit | ✅ | ADMIN |
| Validation des formulaires | ✅ | ADMIN |
| Authentification par formulaire | ✅ | — |
| Contrôle des accès par rôle | ✅ | — |
| Indicateur de stock faible | ✅ | USER / ADMIN |
| Interface responsive Bootstrap | ✅ | — |
| Console H2 (mode dev) | ✅ | — |

---

## 📸 Captures d'Écran

> Ajoutez vos captures d'écran dans le dossier `docs/screenshots/` et référencez-les ici.

```
docs/
└── screenshots/
    ├── login.png
    ├── product-list.png
    ├── product-form.png
    └── product-search.png
```

---

## 🤝 Contribuer

1. Forker le dépôt
2. Créer une branche : `git checkout -b feature/ma-fonctionnalite`
3. Committer vos changements : `git commit -m "feat: ajouter ma fonctionnalité"`
4. Pousser la branche : `git push origin feature/ma-fonctionnalite`
5. Ouvrir une Pull Request

---

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

> Développé dans le cadre d'un TP JEE avec Spring Boot • Inspiré du cours de [Mohammed Youssfi](https://www.youtube.com/watch?v=FHy7raIldgg)
