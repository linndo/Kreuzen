# Exam Preparation Platform for Medical Students

A learning portal for the Faculty of Medicine at Goethe University, designed to support medical students in exam preparation through access to past exam questions.

---

## Overview

The Altklausuren-Lernportal is a full-stack web application and a complete redevelopment of the existing "Kreuzen" platform. The goal is to improve usability, maintainability, and performance using modern web technologies.

---

## Tech Stack

- Frontend: React + TypeScript  
- Backend: Spring Framework  
- Database: PostgreSQL  
- API Documentation: Swagger (OpenAPI)

---


## Repository Structure

The repository is organized into two main directories:

- `kreuzen-frontend/`: React frontend
- `kreuzen-backend/`: Spring backend


### Getting Started

To get the portal running locally, you need to set up both the backend and frontend environments.

#### Prerequisites

- Java 11 or higher for the backend
- Node.js and npm for the frontend
- PostgreSQL as the database

#### Setup

1. **Clone the repository**

3. **Set up the backend**:
    ```bash
    cd kreuzen-backend
    ./gradlew bootRun

2. **Set up the frontend**:
    ```bash
    cd ../kreuzen-frontend
    npm install
    npm start


### Authors

- Linda Pöhlmann
- Amelie Oberkirch
- Marcel Mittenbühler
- Justin Karkossa
- Justin Peschke

## Acknowledgments

- Goethe University Faculty of Medicine for their cooperation and data provision.
- All contributors and previous developers who have worked on the "Kreuzen" project.

