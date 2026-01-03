# CourseApi_by_javaBrains

A simple **Spring Boot REST API** project built using Java and Maven.  
This project demonstrates how to create REST endpoints using **Spring MVC** and test them using **Postman**.

---

## 🚀 Technologies Used

- Java 17
- Spring Boot 2.7.18
- Spring MVC
- Maven
- Git & GitHub

---

## 📁 Project Description

This project provides a basic REST API to manage **Topics**.  
It demonstrates:
- Controller mapping
- POST request handling using `@PostMapping`
- JSON to Java object binding using `@RequestBody`

---

## ▶️ How to Run the Project

### 1️⃣ Clone the repository
```bash
git clone https://github.com/sanchitpdev/CourseApi_by_javaBrains.git
cd CourseApi_by_javaBrains

2️⃣ Build the project

mvn clean install

3️⃣ Run the application

mvn spring-boot:run

The application will start on:

http://localhost:8080

📌 API Endpoints
➕ Create a Topic

    Method: POST

    URL: /topics

Request Body (JSON)

{
  "id": "spring",
  "name": "Spring Framework",
  "description": "Spring Boot and Spring MVC"
}

cURL Example

curl -X POST http://localhost:8080/topics \
-H "Content-Type: application/json" \
-d '{"id":"spring","name":"Spring Framework","description":"Spring Boot and Spring MVC"}'

📂 Project Structure

src
└── main
    ├── java
    │   └── io
    │       └── sanchitpdev
    │           └── springbootstarter
    │               ├── CourseApiApp.java
    │               ├── hello
    │               │   └── HelloController.java
    │               └── topic
    │                   ├── Topic.java
    │                   └── TopicController.java
    └── resources
        └── application.properties

🧠 Important Concepts Used

    @RestController

    @RequestMapping

    @PostMapping

    @RequestBody

    Spring MVC Architecture

    Maven build lifecycle

🛠 Troubleshooting

    Port 8080 already in use

sudo lsof -i :8080
sudo kill -9 <PID>

    Ensure controller packages are sub-packages of the main application class package.

📌 Learning Purpose

This project is created for learning Spring Boot and REST API development, inspired by Java Brains tutorials.
📜 License

Free to use for learning and educational purposes.
