# HealthcareSystem
Clinical data Management 
# HealthcareSystem – Clinical Data Management

## 1. Project Overview

HealthcareSystem is a database project designed to manage hospital and clinical information using SQL.

The project helps organise healthcare information, including patient details, doctors, departments, appointments, medical records, payments, medicines and prescriptions.

The main purpose of this project is to design a relational database, create tables, establish relationships, insert sample data and practise SQL queries for retrieving and analysing healthcare information.

## 2. Project Objectives

- Design a relational database for a healthcare management system.
- Create tables with appropriate data types.
- Define primary keys and foreign key relationships.
- Insert sample healthcare data into database tables.
- Retrieve information using SQL queries.
- Practise joining multiple tables.
- Analyse healthcare data using aggregate functions and grouping.

## 3. Project Structure

The repository is organised into two folders and one main README file.

```text
HealthcareSystem/
│
├── docs/
│   └── ERDiagramv2.png
│
├── sql/
│   ├── 01_create_database.sql
│   ├── 02_sample_data.sql
│   └── 03_practice_queries.sql
│
└── README.md
```

### Folder Description

**docs/**

Contains the Entity Relationship Diagram (ERD), which illustrates the database tables and their relationships.

**sql/**

Contains SQL scripts for database creation, sample data insertion and SQL practice queries.

**README.md**

Provides project information, database structure, objectives and instructions for running the SQL scripts.

## 4. Database Structure

**Database Name:** `healthcare_db_v2`

The HealthcareSystem database contains eight tables:

| Table Name | Description |
|---|---|
| PATIENTS | Stores patient personal information. |
| DEPARTMENTS | Stores hospital department details. |
| DOCTORS | Stores doctor information and specialities. |
| APPOINTMENTS | Stores patient appointment details and status. |
| MEDICAL_RECORDS | Stores patient medical information and diagnosis details. |
| MEDICINES | Stores medicine names, types and prices. |
| PAYMENTS | Stores patient payment information. |
| PRESCRIPTIONS | Stores prescribed medicines, dosage, frequency and duration. |

## 5. Entity Relationship Diagram (ERD)

The Entity Relationship Diagram represents the structure of the HealthcareSystem database.

It shows how different tables are connected using primary keys and foreign keys.

**ER Diagram:**

![HealthcareSystem ER Diagram](docs/ERDiagramv2.png)

## 6. SQL Scripts

### 01_create_database.sql

Creates the healthcare database and its tables.

Includes:
- CREATE DATABASE
- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- Column data types

### 02_sample_data.sql

Inserts sample data into the healthcare database tables.

Includes sample records for patients, doctors, departments, appointments, medicines, medical records, payments and prescriptions.

### 03_practice_queries.sql

Contains 25 SQL practice queries for retrieving and analysing healthcare information.

SQL concepts practised include:

- SELECT and DISTINCT
- WHERE and ORDER BY
- GROUP BY and HAVING
- COUNT, SUM, AVG, MIN and MAX
- INNER JOIN and LEFT JOIN
- Subqueries
- Data filtering and aggregation
- Combining data from multiple tables

## 7. Technologies Used

- SQL – Database creation, data insertion and data analysis.
- MySQL / compatible SQL environment – Working with relational database scripts.
- GitHub – Project storage and version control.
- ER Diagram – Visualising database relationships.

## 8. How to Run the Project

1. Open your SQL database environment.
2. Execute `01_create_database.sql` to create the database and tables.
3. Execute `02_sample_data.sql` to insert sample data.
4. Execute `03_practice_queries.sql` to practise SQL queries.
5. Use SELECT statements to view and analyse the database records.

Make sure to use a database environment compatible with the SQL scripts.

## 9. Learning Outcomes

Through this project, I gained practical experience in:

- Relational database design.
- Database and table creation.
- Primary key and foreign key constraints.
- Inserting and retrieving data.
- Writing SQL queries.
- Joining multiple tables.
- Grouping and aggregating data.
- Understanding relationships between healthcare tables.
- Managing SQL project files using GitHub.

## 10. Conclusion

The HealthcareSystem project provided practical experience in relational database management and SQL.

It helped me understand how healthcare information can be organised into related tables and how SQL queries can be used to retrieve meaningful information.

This project strengthened my SQL fundamentals and improved my practical database management skills.
