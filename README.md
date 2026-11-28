# BanqueWSREST

BanqueWSREST est une application de démonstration construite avec Spring Boot. Elle montre comment exposer des données bancaires simples via des API REST, avec Spring Data JPA, Spring Data REST et Jersey/JAX-RS.

## Fonctionnalités

- Gestion d'entités `Compte` dans une base H2 en mémoire.
- Deux types de comptes : `COURANT` et `EPARGNE`.
- API REST Spring MVC pour consulter les comptes.
- API Spring Data REST générée à partir du dépôt JPA.
- Réponses disponibles en JSON et en XML.
- Création automatique de trois comptes au démarrage de l'application.
- Console H2 intégrée pour inspecter la base de données.

## Technologies

- Java 17
- Spring Boot 3.5.6
- Spring Web MVC
- Spring Data JPA
- Spring Data REST
- Jersey / JAX-RS
- H2 Database
- Lombok
- Maven
- Jackson XML

## Structure du projet

```text
src/main/java/com/example/banquewsrest/
├── BanqueWsrestApplication.java   # Point d'entrée et données initiales
├── MyConfig.java                  # Configuration de Jersey
├── entities/
│   ├── Compte.java                # Entité compte bancaire
│   └── TypeCompte.java            # Enumération des types de compte
├── repositories/
│   └── CompteRepository.java      # Accès JPA aux comptes
└── web/
    ├── CompteRESTController.java  # API REST Spring MVC
    └── CompteJAXRSAPI.java        # Ressources JAX-RS
```

## Modèle `Compte`

| Champ | Type | Description |
|---|---|---|
| `id` | `Long` | Identifiant généré automatiquement |
| `solde` | `double` | Solde du compte |
| `dateCreation` | `Date` | Date de création |
| `type` | `TypeCompte` | `COURANT` ou `EPARGNE` |

## Prérequis

- JDK 17 ou supérieur
- Maven (optionnel : le wrapper Maven est fourni)

## Démarrage

Sous Windows :

```powershell
.\mvnw.cmd spring-boot:run
```

Ou avec Maven installé :

```powershell
mvn spring-boot:run
```

L'application utilise le port **8082**.

## Endpoints

### API Spring MVC

| Méthode | URL | Description |
|---|---|---|
| `GET` | `/banque/comptes` | Retourne la liste des comptes |
| `GET` | `/banque/comptes/{id}` | Retourne un compte par identifiant |

Exemples :

```powershell
curl.exe http://localhost:8082/banque/comptes
curl.exe -H "Accept: application/xml" http://localhost:8082/banque/comptes
curl.exe http://localhost:8082/banque/comptes/1
```

### API Spring Data REST

Spring Data REST est configuré sous le chemin de base `/api` :

```text
GET /api/comptes
GET /api/comptes/{id}
```

Elle permet notamment de parcourir les comptes et leurs liens HATEOAS.

### JAX-RS

Une ressource JAX-RS `CompteJAXRSAPI` est présente dans le projet. Son enregistrement Jersey est actuellement désactivé dans `MyConfig.java` avec l'annotation `@Bean` commentée. Le contrôleur Spring MVC ci-dessus est donc l'API active pour les chemins `/banque/comptes`.

## Console H2

Une fois l'application démarrée, ouvrez :

<http://localhost:8082/h2-console>

Configuration JDBC par défaut :

```text
JDBC URL: jdbc:h2:mem:banque
User Name: sa
Password: (vide)
```

## Tests

Exécuter les tests unitaires et de contexte Spring Boot :

```powershell
.\mvnw.cmd test
```

## Compilation

Créer le fichier JAR exécutable :

```powershell
.\mvnw.cmd clean package
```

Le JAR est généré dans le dossier `target` et peut être lancé avec :

```powershell
java -jar target/BanqueWSREST-0.0.1-SNAPSHOT.jar
```
