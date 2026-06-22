# AI Workflow Note

## Overview

This project was developed using an AI-assisted workflow while ensuring that all architectural decisions, implementation choices, debugging, and final verification were performed manually.

The objective of using AI was to improve development speed without compromising code quality, correctness, or maintainability.

---

# AI Tools Used

The following AI tools were used during development:

* ChatGPT
* GitHub Copilot (where applicable)

These tools were primarily used to accelerate repetitive development tasks, generate boilerplate code, review implementation ideas, and assist with debugging.

---

# Where AI Materially Sped Up Development

AI significantly reduced development time in the following areas:

### Backend

* Spring Boot project structure
* REST API boilerplate
* JPA entity design
* Repository implementation
* Security configuration guidance
* Exception handling suggestions

### Frontend

* React component scaffolding
* Tailwind CSS layouts
* Dashboard UI improvements
* Form validation ideas
* API integration examples

### Documentation

AI assisted in generating:

* README
* Architecture Note
* API documentation
* Submission documentation

---

# AI Generated Output That Was Modified

AI-generated code was **not copied directly into the project without review**.

Several improvements were made manually, including:

* Refactoring component structure
* Renaming variables for readability
* Simplifying service methods
* Improving API flow
* Removing unnecessary code
* Fixing compile-time errors
* Adjusting project architecture
* Improving user interface consistency

Multiple AI-generated suggestions were rejected or rewritten when they:

* Increased unnecessary complexity
* Did not align with the chosen architecture
* Reduced readability
* Introduced compatibility issues
* Did not fit the assignment scope

---

# Manual Verification Process

Every major feature was manually verified before considering it complete.

Testing included:

* User registration
* User login
* JWT authentication
* Document CRUD operations
* Rich text editing
* Dashboard navigation
* Search functionality
* File upload
* Document sharing
* API validation
* Database persistence

The application was tested using:

* Browser testing
* Postman
* Manual end-to-end testing
* Backend console logs
* MySQL database verification

---

# UX Validation

The interface was reviewed to ensure:

* Clear navigation
* Responsive layouts
* Consistent spacing
* Simple user flow
* Readable typography
* Minimal visual clutter

The goal was to create a lightweight editing experience inspired by modern collaborative document editors.

---

# Engineering Decisions

AI was treated as a development assistant rather than an autonomous coding tool.

Final decisions regarding:

* Architecture
* Folder structure
* API design
* Database schema
* Error handling
* Validation
* Feature prioritization

were made manually.

---

# Prioritization

Given the assignment time limit, development focused on delivering a complete vertical slice rather than implementing every possible feature.

Priority was given to:

* Authentication
* Rich Text Editing
* Persistent Documents
* File Upload
* Sharing
* Clean Architecture
* Responsive UI

Advanced collaboration features such as real-time editing and version history were intentionally deferred.

---

# Reliability

To improve reliability:

* Manual testing was performed after each major feature.
* APIs were verified independently.
* Database records were validated.
* Authentication flows were tested multiple times.
* Error scenarios were reviewed.

---

# Conclusion

AI accelerated development by reducing repetitive work and providing implementation guidance.

However, the final application architecture, debugging process, testing strategy, and engineering decisions were the result of manual review and iterative refinement.

The project reflects a balanced AI-assisted workflow where AI improved productivity while engineering judgment remained the primary decision-making factor.
