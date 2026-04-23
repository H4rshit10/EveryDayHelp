# EveryDayHelp 🏥

> A full-stack Service Booking Web Portal built with Spring Boot, Thymeleaf, JPA, and MySQL.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)

---

## 📋 About

**EveryDayHelp** is a service booking web portal that connects users with service providers. The platform features three distinct user roles — Admin, User, and Employee — each with their own dashboard and capabilities.

---

## ✨ Features

### 👤 User Module
- Register and login securely
- Browse and book available services
- View booking history and status
- Cancel or update existing bookings

### 👨‍💼 Employee Module
- View assigned service bookings
- Update booking status (Pending → In Progress → Completed)
- Manage personal profile

### 🔧 Admin Module
- Manage all users and employees
- View all bookings across the platform
- Add/remove services and categories
- Full dashboard with analytics

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 17, Spring Boot 3 |
| Frontend | Thymeleaf, HTML5, CSS3, Bootstrap |
| Database | MySQL 8.0 |
| ORM | Spring Data JPA / Hibernate |
| Security | Spring Security |
| Build Tool | Maven |

---

## 🚀 Getting Started

### Prerequisites

- Java 17+
- MySQL 8.0+
- Maven 3.8+

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/H4rshit10/EveryDayHelp.git
   cd EveryDayHelp/EveryDayHelp
   ```

2. **Configure the database**

   Create a MySQL database:
   ```sql
   CREATE DATABASE everydayhelp;
   ```

   Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/everydayhelp
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   ```

3. **Build and run**
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

4. **Access the application**

   Open your browser and navigate to: `http://localhost:8080`

---

## 📁 Project Structure

```
EveryDayHelp/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/everydayhelp/
│   │   │       ├── controller/
│   │   │       ├── model/
│   │   │       ├── repository/
│   │   │       ├── service/
│   │   │       └── config/
│   │   └── resources/
│   │       ├── templates/
│   │       ├── static/
│   │       └── application.properties
│   └── test/
└── pom.xml
```

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Harshit Yadav** — [@H4rshit10](https://github.com/H4rshit10)
