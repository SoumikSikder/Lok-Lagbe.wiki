# Layered Architecture

After evaluating the requirements of **Lok Lagbe**, we have decided to use **Layered Architecture** as the software architecture for our project. It is well-suited for applications like labor hiring platforms because it separates the system into different layers, each with a specific responsibility. This makes the application more organized, maintainable, and scalable.

---


<p align="center">
  <img width="678" height="355" alt="LayerdArchitecture" src="https://github.com/user-attachments/assets/fd2e5d42-3019-4ae5-bab3-5ec6f7f0417e">
</p>



# Why We Choose Layered Architecture

We choose Layered Architecture because **Lok Lagbe** consists of several features that involve different responsibilities, including:

- User registration and login
- Worker profile management
- Searching for workers
- Booking workers
- Rating and reviewing workers
- Admin management

These features require the user interface, business logic, and database to work together. By separating these responsibilities into different layers, the system becomes easier to develop, maintain, and extend.

---

# Benefits of Layered Architecture

### 1. Separation of Concerns
Each layer has its own responsibility, making the code clean and organized.

### 2. Easier Maintenance
Changes in one layer usually do not affect the other layers.

### 3. Better Team Collaboration
Different team members can work on different layers simultaneously.

### 4. Easier Testing
Each layer can be tested independently, making bugs easier to find and fix.

### 5. Scalability
New features can be added with minimal changes to the existing system.

---

# Why It Fits **Lok Lagbe**

**Lok Lagbe** has clear responsibilities:

- Users interact with the web interface.
- The system processes hiring and booking requests.
- Business rules validate user actions.
- Data is stored in a MySQL database.

Layered Architecture separates these responsibilities into different layers, resulting in a system that is easier to maintain, test, and expand as the platform grows.


