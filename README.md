<div align="center">

# MK Toasted Siopao

**Integrated ordering and inventory management system**

[Repository](https://github.com/ImNatHarvey/MK-Toasted-Siopao)

</div>

## Overview

MK Toasted Siopao is a Java web application that connects a food establishment's online storefront with its business operations. Customers can browse and order products while administrators manage menus, inventory, ingredients and reports.

## 👥 Collaborators

<div align="center">

<table>
  <tr>
    <td align="center"><a href="https://github.com/ImNatHarvey"><img src="https://github.com/ImNatHarvey.png" width="76" alt="@ImNatHarvey"/><br/><sub><b>@ImNatHarvey</b></sub></a></td>
    <td align="center"><a href="https://github.com/xtyannn"><img src="https://github.com/xtyannn.png" width="76" alt="@xtyannn"/><br/><sub><b>@xtyannn</b></sub></a></td>
    <td align="center"><a href="https://github.com/rewisPage"><img src="https://github.com/rewisPage.png" width="76" alt="@rewisPage"/><br/><sub><b>@rewisPage</b></sub></a></td>
    <td align="center"><a href="https://github.com/n4viii"><img src="https://github.com/n4viii.png" width="76" alt="@n4viii"/><br/><sub><b>@n4viii</b></sub></a></td>
  </tr>
</table>

</div>

## Project preview
<!-- INSERT PROJECT COVER HERE: Project banner. Drag the image onto a blank line below this comment in the GitHub editor. -->
![Application preview 1](https://github.com/user-attachments/assets/9b1b7853-dd07-4283-ac38-e54d72905814)
![Application preview 2](https://github.com/user-attachments/assets/6061817e-760e-4c67-bb12-ffd0e9e42b12)
![Additional dashboard preview](https://github.com/user-attachments/assets/7a0c88eb-561f-4996-9596-88f6e460c2f8)

## Features

| Module | Capabilities |
| --- | --- |
| Storefront | Menu browsing, product details, shopping cart and checkout |
| Customer | Account management, order history and support notifications |
| Administration | Product and category management, user roles and order fulfillment |
| Inventory | Raw materials, recipe ingredients and units of measure |
| Reporting | PDF and spreadsheet reporting, operational charts |
| Security | Spring Security and OAuth2 account integration |

## Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | Java 17, Spring Boot 3.2.2, Spring Security, Spring Data JPA |
| Frontend | Thymeleaf, Bootstrap, JavaScript, Chart.js |
| Database | MySQL 8 |
| Reporting | Apache POI, OpenPDF, Flying Saucer |
| Build and deployment | Maven, Lombok, Docker Compose |

## Architecture

```mermaid
flowchart LR
    A[Thymeleaf browser UI] --> B[Spring MVC controllers]
    B --> C[Services and security]
    C --> D[JPA repositories]
    D --> E[(MySQL)]
```

## Getting started

Clone the project:

```bash
git clone https://github.com/ImNatHarvey/MK-Toasted-Siopao.git
cd MK-Toasted-Siopao
```

### Option A — Docker

Install Docker with Compose. Configure the necessary environment variables before starting the containers.

```bash
docker compose up --build
```

### Option B — Local development

Install **JDK 17**, MySQL 8 and a suitable IDE. The Maven wrapper is included. The repository's `pom.xml` specifies Java 17, so the old Java 8 prerequisite is not sufficient.

Linux/macOS:

```bash
./mvnw clean install
./mvnw spring-boot:run
```

Windows:

```cmd
mvnw.cmd clean install
mvnw.cmd spring-boot:run
```

Open `http://localhost:8080/login` when using the default local configuration.

## Configuration

Set the following values privately as required by the application's configuration:

| Variable | Purpose |
| --- | --- |
| `DB_USERNAME` | MySQL username |
| `DB_PASSWORD` | MySQL password |
| `GMAIL_USERNAME` | Email sender address |
| `GMAIL_APP_PASSWORD` | Email app password |
| `MK_ADMIN_USERNAME` | Initial Owner username |
| `MK_ADMIN_PASSWORD` | Initial Owner password |
| `GOOGLE_CLIENT_ID` | OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | OAuth client secret |

The initial Owner account uses the configured admin variables. Never commit real values. Verify database and OAuth configuration against the repository before deployment.

## Project structure

```text
src/main/java/       # Controllers, configuration, models, services and repositories
src/main/resources/  # Templates, static assets and application configuration
pom.xml              # Maven build and dependencies
Dockerfile           # Application container
docker-compose.yml   # Service orchestration
```

## Documentation and limitations

The local application depends on a configured database; email and Google OAuth require their respective service credentials. Use test data when demonstrating orders or customer accounts.

- [Repository](https://github.com/ImNatHarvey/MK-Toasted-Siopao)
