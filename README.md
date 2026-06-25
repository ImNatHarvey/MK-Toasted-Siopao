# MK Toasted Siopao: Integrated E-Commerce and Business Management System

**MK Toasted Siopao** is a comprehensive Java-based web application designed to manage both the online ordering experience for customers and the backend business operations for a food establishment. Built on the Spring Boot framework, the system provides robust e-commerce functionalities, role-based access control, and dynamic inventory tracking.

## 👥 Collaborators

<div align="center">

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/ImNatHarvey">
        <img src="https://github.com/ImNatHarvey.png" width="120px;" />
        <br />
        <b>@ImNatHarvey</b>
      </a>
    </td>

<td align="center">
  <a href="https://github.com/xtyannn">
    <img src="https://github.com/xtyannn.png" width="120px;" />
    <br />
    <b>@xtyannn</b>
  </a>
</td>

<td align="center">
  <a href="https://github.com/rewisPage">
    <img src="https://github.com/rewisPage.png" width="120px;" />
    <br />
    <b>@rewisPage</b>
  </a>
</td>

<td align="center">
  <a href="https://github.com/n4viii">
    <img src="https://github.com/n4viii.png" width="120px;" />
    <br />
    <b>@n4viii</b>
  </a>
</td>

  </tr>
</table>

</div>

---

<img src="https://github.com/user-attachments/assets/9b1b7853-dd07-4283-ac38-e54d72905814" width="100%" alt="System Screenshot">

<img src="https://github.com/user-attachments/assets/6061817e-760e-4c67-bb12-ffd0e9e42b12" width="100%" alt="System Screenshot">

<img src="https://github.com/user-attachments/assets/703b3fcf-6824-48a2-b097-d671b9d5d1b7" width="100%" alt="System Screenshot">


---

## 🛒 System Overview & Ecosystem
The core ecosystem is designed to bridge the gap between public consumers and store administrators, ensuring smooth transactions and efficient kitchen management. 

### 🛍️ E-Commerce & Ordering Mechanics
* **Digital Storefront:** Public and registered users can browse product categories, view item details, and manage their shopping carts (`CartItem`, `CartController`).
* **Order Lifecycle:** Customers can securely submit orders (`OrderSubmitDto`), which are then routed to the backend for processing and fulfillment (`OrderItem`, `OrderRepository`).
* **Role-Based Portals:** The system dynamically routes users based on their roles, offering distinct navigational pathways for Public users, registered Customers, and Administrators (`PublicMenuController`, `CustomerDashboardController`, `AdminDashboardController`).

### 🏢 Backend Business Model
* **Inventory & Recipe Tracking:** The system goes beyond basic product listings by tracking raw materials via Inventory Categories, Inventory Items, and Recipe Ingredients (`InventoryItem`, `RecipeIngredient`). 
* **Unit Standardization:** Administrators can define and manage specific units of measure for accurate ingredient tracking (`UnitOfMeasure`).
* **Site Customization:** Features a dedicated module to update global site settings dynamically (`SiteSettings`).

---

## 🚀 System Features

### 👤 Customer & Public Module
* **Authentication & Profiles:** Supports standard account creation alongside OAuth2 integrations for streamlined login (`CustomOAuth2UserService`). Users can manage their passwords and update profile details (`CustomerProfileDto`, `CustomerPasswordDto`).
* **Shopping Cart:** Provides an interactive cart system allowing users to add, review, and modify items before checkout (`CartService`).
* **Order History:** Allows customers to track their active and past transactions (`CustomerHistoryController`).
* **Support & Alerts:** Users can submit issue reports (`IssueReport`) and receive system alerts via a built-in notification engine (`Notification`).

### ⚙️ Admin Module
* **Centralized Dashboard:** A comprehensive view for administrators to monitor site activity, manage roles, and review customer data (`AdminDashboardController`, `AdminCustomerController`).
* **Product & Menu Management:** Full CRUD (Create, Read, Update, Delete) capabilities for managing the public-facing menu, including products and categories (`AdminProductController`, `AdminProductCategoryController`).
* **Advanced Reporting:** Features a report generation engine capable of exporting business data into PDF format (`PdfService`, `AdminReportController`).
* **System Auditing:** Maintains a secure activity log to track administrative actions and runtime events (`ActivityLogEntry`, `AdminActivityLogController`).

---

## 🛠️ Technical Architecture

### 🧩 Core Framework & Security
* **Spring Boot:** The application is powered by Java and the Spring Boot framework (`MKToastedSiopaoWebsiteApplication.java`), utilizing Maven for dependency management (`pom.xml`).
* **Spring Security:** Employs robust security configurations (`SecurityConfig.java`), custom authentication handlers (`CustomerAuthenticationSuccessHandler`, `CustomAuthenticationFailureHandler`), and login whitespace filtering to sanitize inputs.
* **Global Error Handling:** Utilizes a centralized exception handler (`GlobalExceptionHandler.java`) to intercept and manage application errors gracefully.

### 📊 Data Management & Utilities
* **Data Transfer Objects (DTO):** Heavily utilizes DTOs (e.g., `CustomerCreateDto`, `OrderSubmitDto`) to securely transfer data between the client and server without exposing internal database models.
* **JPA Repositories:** Leverages Spring Data JPA interfaces (`UserRepository`, `ProductRepository`, etc.) for streamlined database interactions and queries.
* **Utility Services:** Integrates automated scheduled tasks (`SchedulingConfig.java`), file storage handling (`FileStorageService`), and automated email dispatching (`EmailService`).

### 🐳 Deployment & Frontend Assets
* **Containerization:** The repository includes a `Dockerfile` and `docker-compose.yml`, enabling seamless containerized deployment and environment orchestration.
* **Static Assets:** The frontend is styled using modular CSS files (`base.css`, `style-admin.css`, `style-public.css`) and dynamic image carousels (`carousel1.jpg`, `carousel2.jpg`, `combo.jpg`).

---

## 📂 Project Structure

The project code is organized within a standard Maven/Spring Boot directory structure as follows:

```text
MK-Toasted-Siopao/
│
├── .mvn/                      # Maven wrapper files
├── src/main/java/com/toastedsiopao/
│   ├── config/                # Security, Web, and Scheduling configurations
│   ├── controller/            # API endpoints and route handlers (Admin, Customer, Public)
│   ├── dto/                   # Data Transfer Objects for secure payload handling
│   ├── model/                 # Database entities (User, Product, Order, Inventory)
│   ├── repository/            # Spring Data JPA interfaces
│   └── service/               # Business logic, PDF generation, and Email services
│
├── src/main/resources/
│   ├── static/css/            # Stylesheets for admin, public, and reporting views
│   ├── static/img/            # Site images and carousel graphics
│   └── application.properties # Core application and database configurations
│
├── docker-compose.yml         # Multi-container Docker configuration
├── Dockerfile                 # Docker image building instructions
└── pom.xml                    # Maven dependencies and build configuration
```
## 🛠️ Tech Stack

* **Backend:** Java 17, Spring Boot 3.2.2 (Web, Security, Data JPA, Mail, OAuth2 Client)
* **Database:** MySQL 8.0
* **Frontend:** Thymeleaf, Bootstrap 5.3, JavaScript, Chart.js
* **Reporting:** Apache POI (Excel), OpenPDF/iText (PDF)
* **Tools:** Maven, Lombok

## ⚙️ Execution and Setup

### 🐳 Running via Docker

#### Prerequisites

* **Docker** – Required for containerizing the application and its dependencies.
* **Docker Compose** – Required to orchestrate and start the application environment.

#### Installation & Setup Guide

**Step 1: Clone the Repository**

Open your terminal and execute the following commands:

```bash
git clone https://github.com/ImNatHarvey/MK-Toasted-Siopao.git<img width="624" height="690" alt="Dashboard" src="https://github.com/user-attachments/assets/7a0c88eb-561f-4996-9596-88f6e460c2f8" />

cd MK-Toasted-Siopao
```

**Step 2: Launch the Application**

Run the following command to automatically build the Docker image and start all required containers:

```bash
docker-compose up --build
```

The application and its supporting services will be initialized automatically through Docker Compose.

---

### ☕ Running via Spring Boot (Local Machine)

#### Prerequisites

* **Java Development Kit (JDK)** – Version 8 or newer is required to compile and run the application.
* **Spring Tool Suite (STS) 4** (Preferred IDE)
* **Maven** – Used for dependency management and project builds.
* **MySQL Server 8.0** (Database).
* **Project Lombok** (Must be installed into the IDE to handle boilerplate code).

#### Installation & Setup Guide

**Step 1: Clone the Repository**

Open your terminal and execute the following commands:

```bash
git clone https://github.com/ImNatHarvey/MK-Toasted-Siopao.git
cd MK-Toasted-Siopao
```

**Step 2: Build the Project**

Use the Maven wrapper included in the repository to download dependencies and compile the application:

**Linux / macOS**

```bash
./mvnw clean install
```

**Windows**

```cmd
mvnw.cmd clean install
```

**Step 3: Launch the Server**

Run the Spring Boot application locally using the following command:

**Linux / macOS**

```bash
./mvnw spring-boot:run
```

**Windows**

```cmd
mvnw.cmd spring-boot:run
```

Once the startup process is complete, the application will be accessible through your configured local server address.

## 🔧 Configuration (Environment Variables)

The application does not use hardcoded credentials. You must set the following **System Environment Variables** on your Windows machine for the application to start:

| Variable Name | Description |
| :--- | :--- |
| `DB_USERNAME` | Your MySQL username (e.g., `root`) |
| `DB_PASSWORD` | Your MySQL password |
| `GMAIL_USERNAME` | Gmail address used for sending system emails |
| `GMAIL_APP_PASSWORD` | The 16-character Google App Password (required for 2FA) |
| `MK_ADMIN_USERNAME` | The username for the initial Admin account |
| `MK_ADMIN_PASSWORD` | The password for the initial Admin account |
| `GOOGLE_CLIENT_ID` | Client ID for Google OAuth Login |
| `GOOGLE_CLIENT_SECRET` | Client Secret for Google OAuth Login |

## 🔑 Default Credentials

Upon the first run, the application creates a default **Owner** account using the variables provided above.

* **Login URL:** `http://localhost:8080/login`
* **Username:** Value of `MK_ADMIN_USERNAME`
* **Password:** Value of `MK_ADMIN_PASSWORD`
