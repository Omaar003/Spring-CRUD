# Spring-CRUD

A Spring Boot CRUD service over a small clinic domain model: patients, doctors, drugs, employees and countries.

## What it is

A practice project for building layered CRUD in Spring Boot: entities mapped to tables, Spring Data repositories per entity, a service layer and a REST controller exposing the operations.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot, Spring Web, Spring Data JPA |
| Build | Maven |

## Entities

`PatientsEntity`, `DoctorsEntity`, `DrugsEntity`, `EmployeesEntity`, `CountriesEntity`, each with its own repository.

## Running it locally

1. Set the datasource in `src/main/resources/application.properties`.
2. Run:

   ```bash
   ./mvnw spring-boot:run
   ```

## Author

Omar Mahmoud AbdElHamied - [LinkedIn](https://www.linkedin.com/in/omar-mahmoud-89030a277)
