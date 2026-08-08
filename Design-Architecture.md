# MVT Architecture

After evaluating the requirements of **Lok Lagbe**, we have decided to use **MVT (Model-View-Template)** architecture as the architectural pattern for our Django-based project. MVT is well-suited for web applications like labor hiring platforms because it separates data management, application logic, and user interface into different components. This makes the application more organized, maintainable, and easier to develop.

<p align="center">
  <img width="708" height="428" alt="Gemini_Generated_Image_e2z1aae2z1aae2z1"
       src="https://github.com/user-attachments/assets/b66902ce-0c9a-4339-9f07-e38a0d74d4f5" />
</p>


## Why We Choose MVT Architecture

We choose MVT Architecture because **Lok Lagbe** consists of several features that involve different responsibilities, including:

* User registration and login
* Worker profile management
* Searching for workers
* Booking workers
* Rating and reviewing workers
* Admin management

These features require the user interface, application logic, and database to work together. MVT separates these responsibilities into three main components: **Model, View, and Template**. This makes the system easier to develop, maintain, and extend.

---

# Components of MVT Architecture

### 1. Model

The **Model** is responsible for managing the application's data and database interactions.

In **Lok Lagbe**, models can represent:

* Users
* Worker profiles
* Bookings
* Reviews and ratings
* Services

The Model communicates with the MySQL database through Django's ORM (Object-Relational Mapping).

### 2. View

The **View** is responsible for handling user requests and implementing the application's logic.

In **Lok Lagbe**, Views can handle operations such as:

* User registration and login
* Searching for workers
* Creating bookings
* Managing worker profiles
* Submitting ratings and reviews

The View receives requests, processes the required operations, and sends the appropriate response.

### 3. Template

The **Template** is responsible for presenting information to users through the web interface.

In **Lok Lagbe**, Templates can provide pages such as:

* Login and registration pages
* Worker profile pages
* Worker search pages
* Booking pages
* Rating and review pages
* Admin-related pages

Templates use HTML along with Django Template Language (DTL) to display dynamic data.

---

# Benefits of MVT Architecture

### 1. Separation of Concerns

Model, View, and Template have separate responsibilities, making the code clean and organized.

### 2. Easier Maintenance

Changes to the user interface, application logic, or database structure can be managed separately.

### 3. Faster Development

Django provides built-in features for Models, Views, Templates, authentication, URL routing, and database operations, reducing development time.

### 4. Better Team Collaboration

Different team members can work on Models, Views, and Templates simultaneously.

### 5. Reusability

Django's components and templates can be reused across different parts of the application, reducing duplicate code.

### 6. Scalability

New features can be added by creating or modifying the required Models, Views, and Templates without significantly affecting other parts of the system.

---

# Why It Fits **Lok Lagbe**

**Lok Lagbe** is being developed using **Django**, which is based on the MVT architectural pattern. The platform has clear responsibilities:

* Users interact with the web interface through Templates.
* Views process user requests and application logic.
* Models manage application data and communicate with the MySQL database.

MVT separates these responsibilities into different components, resulting in a system that is easier to develop, maintain, test, and expand as the **Lok Lagbe** platform grows.

