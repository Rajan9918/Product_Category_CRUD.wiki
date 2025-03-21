
Welcome to the Product_Category_CRUD wiki!

### 1)GitHub Repository

The complete implementation of the test is available on GitHub.

GitHub Link: https://github.com/Rajan9918/Product_Category_CRUD.git

  

### 2) How Did You Run the Code?

To run the code, follow these steps:

Clone the Repository:
```
**git clone** https://github.com/Rajan9918/Product_Category_CRUD.git
```
---
### 3)Database Setup:

Ensure a MySQL database is running locally.

Change username and password based on running system database.

spring.datasource.username=root

spring.datasource.password=root

###  4)Run the Application:

Run the project using Maven:

mvn spring-boot:run

Alternatively, you can use an IDE like IntelliJ or Eclipse to run the ProductCategoryApplication class.

### 5)Access the Application:

The application will be available at: http://localhost:8080.

 Run the Application:

 Ensure the application is running at http://localhost:8080.

---
**_Use Postman To Test Application._**
---
###  6) Category APIs :

**Get All Categories (with Pagination):**

GET http://localhost:8080/api/categories?page=0

**Get Categories By Id :**

GET http://localhost:8080/api/categories/{id}

**Add a Category:**

POST http://localhost:8080/api/categories

Body: { "name": "Electronics" }

**Update a Category:**

PUT http://localhost:8080/api/categories/1

Body: { "name": "Updated Category" }

**Delete a Category:**

DELETE http://localhost:8080/api/categories/1

---
### 7)Product APIs:

**Get All Products (with Pagination):**

GET http://localhost:8080/api/products?page=0

**Get Products By Id :**

GET http://localhost:8080/api/products/{id}

**Add a Product:**

POST http://localhost:8080/api/products

Body: { "name": "Phone", "price": 699.99, "category": { "id": 1 } }

**Update a Product:**

PUT http://localhost:8080/api/products/1

Body: { "name": "Updated Phone", "price": 799.99, "category": { "id": 1 } }

**Delete a Product:**

DELETE http://localhost:8080/api/products/1

---

Verify Server-Side Pagination:  

Use the page parameter in the GET requests, e.g., GET http://localhost:8080/api/categories?page=1.

### 8)Category-Product Relationship:


Fetch a single product, and verify that its associated category details are included in the response:

GET http://localhost:8080/api/products/1

  

### 9) Database Design

ER Diagram

Entities:

  

**Category:**
```
id (Primary Key)

name (Unique, Not Null)
```

**Product:**
```
id (Primary Key)

name (Not Null)

price (Decimal)

category\_id (Foreign Key referencing Category)

```
--- 
### 10)Relationships:

One-to-Many: A category can have multiple products.

  

### 11) Highlights

**Annotation-Based Configuration**: Used Spring Boot annotations for configuration.

**Server-Side Pagination**: Implemented pagination for both categories and products using Spring Data JPA.

**One-to-Many Relationship**: Established a proper relationship between Category and Product.



