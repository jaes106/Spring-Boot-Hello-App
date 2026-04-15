# Hello Messaging App (Spring Boot)

## Overview
This project demonstrates basic Spring Boot REST API concepts using multiple use cases (UCs). It covers different HTTP methods and ways of passing data in REST APIs.

## Tech Stack
- Java
- Spring Boot
- Spring Web

## Use Cases

### UC1: Basic Hello API
- GET request
- Returns simple hello message

### UC2: Hello with Query Parameter
- GET request
- Accepts name as query parameter

### UC3: Hello with Path Variable
- GET request
- Accepts name as path variable

### UC4: Hello with Request Body
- POST request
- Accepts JSON body

### UC5: Hello with Path + Query
- PUT request
- Accepts path variable + query parameter

## API Endpoints

| UC  | Method | Endpoint |
|-----|--------|---------|
| UC1 | GET    | /hello |
| UC2 | GET    | /hello/query?name=Mark |
| UC3 | GET    | /hello/param/Mark |
| UC4 | POST   | /hello/post |
| UC5 | PUT    | /hello/put/Mark?lastName=Taylor |

## How to Run
```bash
./mvnw spring-boot:run
