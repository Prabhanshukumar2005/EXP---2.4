# EXP---2.4
This repo contains Java programs demonstrating **JDBC connectivity**, **CRUD operations**, and **MVC architecture** for database applications.  

---

## Projects

### 1. Fetch Employee Data
- Connects to MySQL and retrieves data from `Employee` table (`EmpID`, `Name`, `Salary`).  
- Demonstrates JDBC connection, `Statement`, and `ResultSet`.  

### 2. Product CRUD Application
- Menu-driven program to **Create, Read, Update, Delete** products.  
- Table: `Product` (`ProductID`, `ProductName`, `Price`, `Quantity`).  
- Uses `PreparedStatement` and transaction handling (`commit`/`rollback`).  

### 3. Student Management with MVC
- **Model:** `Student` class (`StudentID`, `Name`, `Department`, `Marks`).  
- **View:** Menu-driven interface for CRUD operations.  
- **Controller:** Handles all JDBC operations using secure queries.  

---

## Requirements
- Java JDK 8+  
- MySQL database  
- MySQL JDBC Driver (`mysql-connector-java`)  

---

## How to Run
1. Clone the repo:  
   ```bash
   git clone https://github.com/yourusername/Java-JDBC-MVC-Projects.git
