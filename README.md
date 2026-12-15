# Employee Management System

A full-stack web application to manage employee records with secure user login.

## Tech Stack
- Backend: Java, Spring Boot, Spring Data JPA, Spring Security
- Database: MySQL
- Frontend: React (Vite), Axios
- Tools: Git, GitHub, Maven

## Features
- User registration and login with Spring Security
- Add, view, update and delete employees (CRUD)
- Protected routes on the frontend
- Layered backend: Entity, Repository, Service, Controller

## Project Structure
- backend/  - Spring Boot REST API
- frontend/ - React user interface

## Setup

### Backend
1. Create a MySQL database and update the DB URL, username and password in
   `backend/src/main/resources/application.properties`
2. Run:
   cd backend
   mvnw spring-boot:run
3. Create a login user:
   POST http://localhost:8080/register
   {"username": "your_username", "password": "your_password"}

### Frontend
1. Copy `.env.example` to `.env` and set the same username and password.
2. Run:
   cd frontend
   npm install
   npm run dev

## Author
V. Raga Sri Tanmai
B.Tech CSE, PSCMR College of Engineering and Technology
