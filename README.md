# Java Web & REST API Development (Module 05)

A **Spring Boot REST API** for User Management with CRUD operations, JPA/Hibernate, request validation, and error handling, built for the **Codomax Digital Solutions** internship programme.

## Learning Notes
- **HTTP & REST:** Built RESTful endpoints using `@RestController`, `@GetMapping`, `@PostMapping`, `@PutMapping`, and `@DeleteMapping` with JSON payloads and proper HTTP status codes (`200`, `201`, `400`, `404`).
- **MVC Architecture:** Separated request handling (`UserController`), business logic (`UserService`), and persistence (`UserRepository` extending `JpaRepository`).
- **JPA/Hibernate & Validation:** Mapped `User` entity to `users` table with Hibernate ORM and `@Valid` constraints (`@NotBlank`, `@Email`, `@Size`), plus `@ExceptionHandler` for clean error responses.

## REST Endpoints (`/api/users`)
- `POST /api/users` — Create a new user
- `GET /api/users` — Fetch all users
- `GET /api/users/{id}` — Fetch user by ID
- `PUT /api/users/{id}` — Update user details
- `DELETE /api/users/{id}` — Delete user by ID
-
