# 📘 Spring Data REST – Repository Without Controller

## 🚀 Introduction
Spring Data REST allows you to automatically expose RESTful APIs using your repository layer, without writing any controller code. It reduces boilerplate and speeds up backend development.

---

## 📦 Dependency

Add this in your `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-rest</artifactId>
</dependency>
```

---

## 🏗️ Repository Setup

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface JobRepo extends JpaRepository<Job, Integer> {
}
```

No controller needed ✅

---

## ⚙️ How It Works

Spring Data REST automatically:
- Scans your repository
- Creates REST APIs
- Handles CRUD operations
- Converts JSON ↔ Java (using Jackson)

---

## 🔗 Auto-Generated Endpoints

| Method | Endpoint        | Description        |
|--------|----------------|--------------------|
| GET    | /jobses        | Fetch all jobs     |
| GET    | /jobses/{id}   | Fetch single job   |
| POST   | /jobses        | Create job         |
| PUT    | /jobses/{id}   | Update job         |
| DELETE | /jobses/{id}   | Delete job         |

---

## 🔄 Flow

Client → Repository → Database → Response

(Spring internally handles controller + service)

---

## 🧾 Example Response

```json
{
  "jobRole": "Backend",
  "jobDesc": "Spring Boot",
  "salary": 70,
  "_links": {
    "self": {
      "href": "http://localhost:8080/jobses/2"
    }
  }
}
```

---

## 🔗 HATEOAS

- `_links.self` → current resource
- Helps API navigation

---

## ✅ Advantages

- No controller required
- Faster development
- Less code

---

## ⚠️ Limitations

- Less control over logic
- Not good for complex apps

---

## 🎯 Conclusion

Spring Data REST exposes your database as REST APIs automatically using repositories, making CRUD development fast and simple.
