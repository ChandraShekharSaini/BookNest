# 📚 BookNest – Online Book Store (Microservices)

BookNest is a scalable and cloud-ready **Book E-commerce Platform** built using **Java 17**, **Spring Boot**, and **Microservices Architecture**. The application enables users to browse books, manage carts, securely authenticate, and make online payments using **Razorpay Payment Gateway**. It follows modern cloud-native development practices and is designed for deployment on AWS.

---

# 🚀 Features

* User Registration & Login
* JWT-based Authentication & Authorization
* Browse and Search Books
* Shopping Cart Management
* Order Management
* **Razorpay Payment Gateway Integration**
* Secure RESTful APIs
* Microservices Architecture
* API Gateway
* Eureka Service Discovery
* Centralized Configuration
* Database Integration with MySQL
* Global Exception Handling
* Input Validation
* Logging & Monitoring
* AWS Cloud Deployment
* Responsive React Frontend

---

# 🛠 Tech Stack

## Backend

* Java 17
* Spring Boot
* Spring Security
* Spring Data JPA
* Hibernate
* Spring Cloud
* REST APIs

## Frontend

* React.js
* JavaScript (ES6+)
* HTML5
* CSS3
* Tailwind CSS
* Axios

## Architecture

* Microservices Architecture
* API Gateway
* Eureka Service Discovery
* Spring Cloud Config Server
* REST Communication

## Database

* MySQL

## Payment Gateway

* Razorpay

## Build Tool

* Maven

## Cloud & DevOps

* AWS EC2
* AWS RDS
* AWS S3
* AWS IAM
* AWS CloudWatch
* Nginx
* Git & GitHub

---

# 📁 Project Structure

```text
BookNest/
│
├── api-gateway/
├── config-server/
├── service-registry/
├── auth-service/
├── user-service/
├── book-service/
├── cart-service/
├── order-service/
├── payment-service/
├── frontend/
└── README.md
```

---

# ⚙️ Prerequisites

Before running the project, install the following:

* Java 17
* Maven 3.9+
* Node.js & npm
* MySQL
* Git
* IntelliJ IDEA / Eclipse
* Razorpay Test Account
* AWS Account (Optional)

---

# 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/ChandraShekharSaini/BookNest.git

cd BookNest
```

### Configure the Backend

Update your `application.properties` or `application.yml`.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/booknest
spring.datasource.username=root
spring.datasource.password=your_password
```

### Configure Razorpay

```properties
razorpay.key_id=YOUR_KEY_ID
razorpay.key_secret=YOUR_KEY_SECRET
```

### Build the Project

```bash
mvn clean install
```

### Run Backend Services

```bash
mvn spring-boot:run
```

or

```bash
java -jar target/service-name.jar
```

### Run the Frontend

```bash
cd frontend

npm install

npm run dev
```

---

# ☁️ AWS Deployment

BookNest can be deployed using:

* AWS EC2
* AWS RDS
* AWS S3
* AWS IAM
* AWS CloudWatch
* Nginx Reverse Proxy

---

# 🔒 Security

* JWT Authentication
* Spring Security
* Role-Based Authorization
* BCrypt Password Encryption
* Secure REST APIs
* Environment Variable Configuration

---

# 🛠 Future Enhancements

* Docker
* Kubernetes
* GitHub Actions CI/CD
* AWS ECS
* Redis Caching
* Apache Kafka
* Elasticsearch
* Prometheus & Grafana
* Email Notifications
* Wishlist
* Product Reviews & Ratings
* AI-based Book Recommendation System

---

# 👨‍💻 Author

**Chandra Shekhar Saini**

**Java Full Stack Developer**

📧 Email: [chandrashekharsaini322@gmail.com](mailto:chandrashekharsaini322@gmail.com)

🔗 LinkedIn: https://www.linkedin.com/in/chandra-shekhar-saini-772b53249/

💻 GitHub: https://github.com/ChandraShekharSaini

---

# ⭐ Support

If you found this project helpful, please consider giving it a **⭐ Star** on GitHub. Your support motivates future improvements and helps others discover the project.
