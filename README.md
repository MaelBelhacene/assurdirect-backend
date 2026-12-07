# AssurDirect Backend

Backend Spring Boot minimal pour vérifier le pipeline CI/CD : l'endpoint de santé
`GET /api/health` répond `UP` si PostgreSQL est joignable.

## Prérequis

- JDK 17
- Maven 3.9+
- PostgreSQL pour les tests d'intégration
- Docker pour construire l'image

## Tests

Définir les variables de connexion PostgreSQL, puis lancer `mvn verify` :

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5432/assurdirect"
$env:SPRING_DATASOURCE_USERNAME = "assurdirect"
$env:SPRING_DATASOURCE_PASSWORD = "<mot-de-passe-local>"
mvn verify
```

Les pipelines GitLab et GitHub Actions lancent `mvn verify` avec un service
PostgreSQL éphémère. Le test unitaire utilise un `JdbcTemplate` simulé ; le test
d'intégration appelle le service et vérifie une vraie requête SQL.

## Image Docker

Après compilation :

```powershell
mvn clean package -DskipTests
docker build -t assurdirect-backend:local .
docker run --rm -p 8080:8080 `
  -e SPRING_DATASOURCE_URL="jdbc:postgresql://host.docker.internal:5432/assurdirect" `
  -e SPRING_DATASOURCE_USERNAME="assurdirect" `
  -e SPRING_DATASOURCE_PASSWORD="<mot-de-passe-local>" `
  assurdirect-backend:local
```

## Configuration GitLab et AWS

Le fichier `.gitlab-ci.yml` doit être exécuté par un projet GitLab avec un runner
autorisant Docker-in-Docker. Configurer dans les variables CI/CD, sans les commiter :

- `AWS_ACCOUNT_ID`, `AWS_REGION` et `AWS_ROLE_ARN` pour le push ECR via OIDC ;
- `ECS_CONTAINER_NAME` ;
- `ECS_STAGING_CLUSTER`, `ECS_STAGING_SERVICE`,
  `ECS_STAGING_TASK_DEFINITION` ;
- `ECS_PRODUCTION_CLUSTER`, `ECS_PRODUCTION_SERVICE`,
  `ECS_PRODUCTION_TASK_DEFINITION`.

Le rôle IAM doit faire confiance au jeton OIDC du projet GitLab et autoriser les
opérations ECR/ECS nécessaires, y compris `iam:PassRole`. La branche `main` doit
être utilisée pour le push et le déploiement ; le job de production est manuel.

## GitHub Actions

Le dépôt GitHub utilise aussi `.github/workflows/ci-cd.yml` : les tests,
CodeQL et Gitleaks s'exécutent sur push/PR. La publication ECR et le déploiement
Staging s'activent sur `main` quand les variables nécessaires sont définies.
La production est déclenchée uniquement par `workflow_dispatch` sur `main` avec
l'option `deploy_production` cochée. Le contrôle par approbateurs est à activer
dans **Settings → Environments → production**.

Dans **Settings → Secrets and variables → Actions → Variables**, définir :

- `AWS_ROLE_ARN`, `AWS_REGION` ;
- `ECR_REPOSITORY` (facultatif, valeur par défaut `portail-backend`) ;
- `ECS_CONTAINER_NAME` ;
- `ECS_STAGING_CLUSTER`, `ECS_STAGING_SERVICE`,
  `ECS_STAGING_TASK_DEFINITION` ;
- `ECS_PRODUCTION_CLUSTER`, `ECS_PRODUCTION_SERVICE`,
  `ECS_PRODUCTION_TASK_DEFINITION`.

Configurer le rôle IAM pour accepter GitHub OIDC pour la branche `main` (push ECR)
et les environnements `staging` et `production` (déploiements), puis lui accorder
les autorisations ECR, ECS et `iam:PassRole` requises. Le dépôt ECR, les
clusters/services ECS et leurs définitions de tâches doivent exister avant le
déploiement.
