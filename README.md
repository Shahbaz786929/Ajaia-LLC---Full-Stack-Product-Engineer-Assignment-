# AI Docs - AI-Native Collaborative Document Editor

## Overview

AI Docs is a modern collaborative document editor built as part of the **Ajaia Full Stack Product Engineer Assignment**.

The application allows users to create, edit, organize, and manage rich-text documents through a clean and responsive interface. It focuses on providing a lightweight Google Docs–inspired experience while keeping the implementation simple and maintainable.

---

# Features

## Authentication

* User Registration
* User Login
* Password Encryption using BCrypt
* JWT Authentication
* Protected APIs

---

## Document Management

* Create Documents
* Rename Documents
* Edit Rich Text Documents
* Delete Documents
* Save Documents
* Reopen Saved Documents

---

## Rich Text Editor

* Bold
* Italic
* Underline
* Headings
* Bullet List
* Ordered List
* Text Alignment
* Rich HTML Content Storage

---

## Dashboard

* Responsive Dashboard
* Search Documents
* Recently Updated Documents
* Create New Document
* Delete Document
* Edit Existing Document

---

## File Upload

Supported Formats

* TXT
* Markdown (.md)

Uploaded files can be converted into editable documents.

---

## Document Sharing

* Share document with another user
* Owner and Shared document separation
* Shared document access

---

## Technology Stack

### Frontend

* React
* Vite
* Tailwind CSS
* React Router
* Axios
* React Quill

### Backend

* Java
* Spring Boot
* Spring Security
* Spring Data JPA
* Hibernate
* JWT
* MySQL

---

## Project Structure

```
frontend/
    src/
        pages/
        components/
        services/
        context/

backend/
    src/
        controller/
        service/
        repository/
        entity/
        config/
        security/
```

---

# Local Setup

## Backend

### Clone Repository

```bash
git clone <backend-repository>
```

### Configure Database

Create MySQL Database

```
ai_docs_app
```

Update

```
application.properties
```

with your database credentials.

---

### Run Backend

```bash
mvn spring-boot:run
```

Backend runs on

```
http://localhost:8080
```

---

## Frontend

Install dependencies

```bash
npm install
```

Run

```bash
npm run dev
```

Frontend runs on

```
http://localhost:5173
```

---

# API Overview

Authentication

```
POST /api/auth/register

POST /api/auth/login
```

Documents

```
GET /api/documents

POST /api/documents

PUT /api/documents/{id}

DELETE /api/documents/{id}
```

Sharing

```
POST /api/share/{documentId}

GET /api/share/{email}
```

Upload

```
POST /api/files/upload
```

---

# Validation

* Required Fields Validation
* Password Validation
* File Type Validation
* Backend Exception Handling

---

# Testing

Application was tested using

* Browser Testing
* Postman
* Manual End-to-End Testing

---

# Future Improvements

* Real-time Collaboration
* Version History
* Export to PDF
* Markdown Export
* Comments
* Role-Based Sharing
* Presence Indicators

---

# Deployment

Frontend

Not Deployed

Backend

Not Deployed

This project can be deployed easily using Vercel (Frontend) and Railway (Backend).

---

# Author

Mohammad Shahbaz

Java Full Stack Developer

---

# License

This project was developed solely for the Ajaia Full Stack Product Engineer Assignment.
