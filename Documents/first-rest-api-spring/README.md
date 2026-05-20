# First Rest API - Spring Boot Application (Task 2)

[cite_start]This repository contains the complete implementation of **Task 2**, developed as part of the Spring Framework course at Vistula University[cite: 1, 3]. [cite_start]The application is a fully functional backend REST API utilizing Spring Data JPA, Hibernate, and an H2 In-Memory Database to manage a collection of products[cite: 3, 47, 229].

## Project Structure & Stereotypes
[cite_start]The application strictly follows architectural best practices by splitting the logical layers into dedicated packages inside the main package[cite: 50, 53]:
- [cite_start]`api`: Contains `ProductController` annotated with `@RestController` to expose HTTP endpoints[cite: 52, 54].
- [cite_start]`domain`: Contains the `Product` class annotated with `@Entity`[cite: 52, 251].
- [cite_start]`repository`: Contains the `ProductRepository` interface extending `JpaRepository`[cite: 52, 264, 265].
- [cite_start]`service`: Contains `ProductService` annotated with `@Service` to process business logic[cite: 52, 58].
- [cite_start]`support`: Contains utility tools such as `ProductMapper` and the global exception handling infrastructure[cite: 52, 58, 150].

---

## Use Cases & API Testing (Swagger UI Documentation)

[cite_start]Below is the detailed walkthrough of all implemented HTTP methods tested through Swagger UI at `http://localhost:8080/swagger-ui/index.html`[cite: 3, 118].

### 1. Create a Product (POST)
- [cite_start]**HTTP Method:** `POST` [cite: 4]
- [cite_start]**Endpoint:** `/api/v1/products` [cite: 84]
- [cite_start]**Expected Status:** `201 Created` [cite: 90]
- [cite_start]**Description:** Receives a JSON body containing product data, converts it into a `ProductRequest`, maps it to an entity, and persists it into the H2 Database[cite: 54, 55, 101, 103].

#### Input Request Body:
![Create Product Input](screenshots/post.png)

#### Output Result (201 Created):
![Create Product Result](screenshots/post2.png)

---

### 2. Get All Products (GET)
- [cite_start]**HTTP Method:** `GET` [cite: 4]
- [cite_start]**Endpoint:** `/api/v1/products` [cite: 200]
- [cite_start]**Expected Status:** `200 OK` [cite: 201]
- [cite_start]**Description:** Retrieves the complete list of products currently stored in the database memory[cite: 207, 208]. [cite_start]If no records exist, it returns an empty array[cite: 204].

#### Fetching All Records:
![Get All Products View 1](screenshots/get-all.png)
![Get All Products View 2](screenshots/get-all-2.png)

---

### 3. Get Product by ID (GET)
- [cite_start]**HTTP Method:** `GET` [cite: 4]
- [cite_start]**Endpoint:** `/api/v1/products/{id}` [cite: 127]
- [cite_start]**Expected Status:** `200 OK` [cite: 144]
- [cite_start]**Description:** Extracts the resource identifier using `@PathVariable` and queries the database layer[cite: 139, 142]. [cite_start]It returns the exact match in a JSON response wrapper[cite: 144].

![Get Product By ID](screenshots/get-by-id.png)

---

### 4. Exception Handling - Product Not Found (404 Error)
- [cite_start]**HTTP Method:** `GET` [cite: 4]
- [cite_start]**Endpoint:** `/api/v1/products/{id}` (Using a non-existing ID) [cite: 127, 146]
- [cite_start]**Expected Status:** `404 Not Found` [cite: 170]
- [cite_start]**Description:** When requesting an invalid ID, the system intercepts the fallback through a custom supplier and captures it centrally via `@RestControllerAdvice`[cite: 161, 167]. [cite_start]Instead of an unhandled 500 Internal Server Error, a clean error structure is transmitted back to the client[cite: 148, 150, 166].

![Exception Handling 404](screenshots/error-404.png)

---

### 5. Update a Product (PUT)
- [cite_start]**HTTP Method:** `PUT` [cite: 4, 180]
- [cite_start]**Endpoint:** `/api/v1/products/{id}` [cite: 181]
- [cite_start]**Expected Status:** `200 OK` [cite: 182]
- [cite_start]**Description:** Selects an existing resource based on its path variable, alters its attributes with the newly provided raw JSON payload data, and saves the updated state back into storage[cite: 181, 189, 193].

#### Input Update Parameters:
![Update Product Input](screenshots/put.png)

#### Updated Result State:
![Update Product Result](screenshots/put-2.png)

---

### 6. Delete a Product (DELETE)
- [cite_start]**HTTP Method:** `DELETE` [cite: 4, 217]
- [cite_start]**Endpoint:** `/api/v1/products/{id}` [cite: 214]
- [cite_start]**Expected Status:** `204 No Content` [cite: 219]
- [cite_start]**Description:** Checks for resource existence[cite: 221, 222]. [cite_start]Upon successful matching, triggers structural deletion from the H2 memory tables and confirms the transaction back to the client without dropping any body content[cite: 219, 223, 225].

![Delete Product](screenshots/delete.png)