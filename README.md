

# STech CRM – Enterprise Customer Relationship Management System

### Full-Stack Web Application | Python | Flask | React.js | PostgreSQL

STech CRM is a full-stack Customer Relationship Management application designed to manage customer information, employees, service operations, appointments, engineer assignments, and inventory activities through a centralized platform.

The application implements **Role-Based Access Control (RBAC), PIN Code-Based ASC Mapping, Automated Service Call Assignment, and End-to-End Service Call Management** to streamline business operations across multiple Authorized Service Centres (ASCs).

The system is designed around five operational roles, each with specific responsibilities and access permissions.

---

## 📌 Project Overview

The main objective of STech CRM is to simplify and centralize business and field-service operations.

It provides a structured workflow where new customer service calls are registered, mapped to the appropriate ASC using customer PIN codes, assigned to engineers through appointment scheduling, and managed until final closure.

The application also maintains ASC-level data isolation, ensuring that users can access information according to their assigned roles and operational scope.

## 🛠️ Technology Stack

| Category             | Technologies                     |
| -------------------- | -------------------------------- |
| Programming Language | Python, JavaScript, SQL          |
| Backend              | Flask                            |
| Frontend             | React.js                         |
| Database             | PostgreSQL                       |
| API Communication    | REST APIs, Axios                 |
| Authentication       | JWT                              |
| Access Control       | Role-Based Access Control (RBAC) |
| Database Queries     | SQL                              |
| Development Tools    | Git, GitHub, VS Code             |

---

## 👥 1. Multi-Role Access Management

One of the major features of STech CRM is its multi-role architecture.

The application supports five primary user roles:

### 1. Super Admin

- Has system-level administrative access.
- Can register new service calls.
- Can manage and monitor service operations.
- Can close service calls.
- Has access according to Super Admin permissions.

### 2. Admin

- Handles administrative operations.
- Can register new customer service calls.
- Manages service call updates and appointments.
- Can close service calls.
- Accesses operational data according to assigned permissions.

### 3. ASC (Authorized Service Centre)

- Handles service operations for its assigned service centre.
- Accesses service calls mapped to its own ASC.
- Manages appointment-related activities.
- Assigns engineers to service appointments.
- Can close service calls.

### 4. Engineer

- Accesses assigned service calls.
- Views customer and service-related information.
- Downloads service job cards.
- Views customer location for field visits.
- Works on assigned service activities.

### 5. Inventory Master

- Has a dedicated inventory-related operational role.
- Accesses inventory functionality according to assigned permissions.

### Role-Based Access Control

- Different roles have different access permissions.
- ASC users are restricted to their respective service centre's data.
- One ASC cannot view or access another ASC's service calls.
- Engineers work within their assigned operational scope.
- Administrative actions are restricted according to role permissions.

---

## 🔄 2. End-to-End Service Call Management

The service call management workflow is one of the core functionalities of STech CRM.

The system manages service requests from initial registration to final closure.

### Step 1: New Service Call Registration

- New service calls can be registered by Super Admin and Admin.
- Customer information and PIN code are entered during registration.
- The PIN code is used to identify the appropriate ASC.
- Normal call registration does not require manual ASC selection.

### Step 2: Automatic PIN Code-Based ASC Mapping

- The system identifies the mapped ASC using the customer's PIN code.
- The newly registered call is automatically assigned to the corresponding ASC Admin's ID.
- Calls are routed according to predefined PIN code and ASC mapping.

### Step 3: Appointment Scheduling

- The service call can be updated through the appointment workflow.
- An appointment is scheduled for the service request.
- The respective ASC assigns an engineer during the appointment process.

### Step 4: Engineer Assignment

- The selected engineer's ID is associated with the appointment and service call.
- The assigned call becomes available under the engineer's account.
- Engineers can access their assigned service requests.

### Step 5: Engineer Service Operations

Engineers can:

- View assigned service calls.
- Access customer service details.
- Download job cards.
- View customer location for service visits.
- Carry out assigned field-service activities.

### Step 6: Location Tracking

- Customer location can be viewed by the engineer.
- Engineer location tracking is supported for field-service operations.
- Location information helps monitor service activities.

### Step 7: Service Call Closure

Service calls can be closed by:

- Super Admin
- Admin
- ASC Admin

The application supports service-call management throughout the complete operational lifecycle.

### Complete Service Workflow

**New Call Registration → PIN Code Verification → Automatic ASC Mapping → ASC Admin Assignment → Appointment Scheduling → Engineer Assignment → Job Card Generation/Download → Customer Location Access → Field Service → Call Closure**

---

## 🔐 3. ASC-Level Data Isolation

STech CRM follows an ASC-based service allocation and data access approach.

Key capabilities:

- PIN code-based service centre identification.
- Automatic service call routing.
- ASC-specific service call access.
- Engineer assignment within the respective ASC.
- Restriction on cross-ASC service call visibility.
- Role-based access to operational information.

This architecture helps maintain data separation between different service centres.

---

## 📅 4. Appointment & Engineer Management

The appointment workflow connects service calls with field engineers.

Key functionalities:

- Service call updates.
- Appointment scheduling.
- Engineer selection and assignment.
- Engineer-specific call allocation.
- Customer details and location access.
- Job card download for service activities.

---

## 📍 5. Customer & Engineer Location Management

The application supports location-related functionality for field-service operations.

- Customer location viewing for engineer visits.
- Engineer location tracking.
- Location support for service operations.

---

## 📦 6. Inventory Management

STech CRM includes inventory-related operations and a dedicated Inventory Master role.

The inventory functionality is intended to support stock-related and service-part management activities.

---

## 📊 7. Other CRM Functionalities

The application also includes business operation modules such as:

- Dashboard
- Customer Management
- Employee Management
- User Management
- Service Call Management
- Appointment Management
- ASC Assignment Management
- Engineer Visit Management
- Repair Management
- Inventory-related Operations

---

## ⚙️ 8. Backend & API Development

The backend is developed using Python and Flask.

Technical implementation includes:

- REST API development.
- Frontend and backend API integration.
- PostgreSQL database connectivity.
- SQL-based data operations.
- JWT-based authentication.
- Role-based access management.
- Business workflow implementation.

## 🖥️ 9. Frontend Development

The frontend is developed using React.js.

Key implementation areas:

- Component-based UI development.
- API integration using Axios.
- Dashboard and management interfaces.
- Role-specific application access.
- Forms, tables, and operational workflows.

---

## 🏗️ 10. Application Architecture

The application follows a frontend-backend-database architecture.

```text
          React.js Frontend
                 |
                 |
             Axios API
                 |
                 |
          Flask REST Backend
                 |
          Authentication
              (JWT)
                 |
          Role-Based Access
                 |
                 |
          Business Logic
                 |
                 |
           PostgreSQL
```

---

## 💡 Key Technical Highlights

- Full-stack application development.
- Five-role user access architecture.
- JWT-based authentication.
- PIN code-based automatic ASC mapping.
- Automated service call assignment.
- Appointment-based engineer allocation.
- ASC-level data isolation.
- Engineer job card functionality.
- Customer location access.
- Engineer location tracking.
- End-to-end service call lifecycle management.
- React and Flask API integration.
- PostgreSQL database management.

---

## 📸 Application Screenshots

Screenshots of the actual application will be added here to demonstrate its major functionalities.

Suggested screenshots\:ye&#x20;
1.inventory dashboard <img width="1600" height="780" alt="image (11)" src="https://github.com/user-attachments/assets/64c0cdbc-ce8e-49ea-a5b8-42dec8ddc4e3" />

2. Super Admin Dashboard<img width="1600" height="780" alt="image (11)" src="https://github.com/user-attachments/assets/0c9071df-2dba-4957-9c60-31b802384126" />

3. Admin Dashboard<img width="1600" height="788" alt="image (13)" src="https://github.com/user-attachments/assets/2635fec4-c7cf-49a6-9810-26996c9b4e4a" />

4. New Service Call Registration<img width="1600" height="771" alt="image (8)" src="https://github.com/user-attachments/assets/b286e1a9-ed5a-4870-a674-1e2feac28ee5" />

5. Engineer Dashboard<img width="1600" height="750" alt="image (21)" src="https://github.com/user-attachments/assets/7577752f-cb8c-443b-8d0e-7d07a8ea96c9" />

6. Appointment Management<img width="1600" height="900" alt="image (19)" src="https://github.com/user-attachments/assets/df94b7aa-b808-434c-a981-62b06a189a02" />

<img width="1600" height="795" alt="image (18)" src="https://github.com/user-attachments/assets/b143c4e8-2c8e-4d77-b98d-67b73ebb29ae" />
<img width="1600" height="900" alt="image (17)" src="https://github.com/user-attachments/assets/95f2ce42-8874-4e00-a2d5-90aca21adcec" />
<img width="1600" height="900" alt="image (15)" src="https://github.com/user-attachments/assets/fd8b2d34-41bb-4b15-9253-29a9ae0ee952" />
<img width="1600" height="900" alt="image (14)" src="https://github.com/user-attachments/assets/060dea46-e04f-44c1-84c0-74347f33e210" />
<img width="1600" height="761" alt="image (12)" src="https://github.com/user-attachments/assets/95f6a209-439c-4179-9a06-a97d396a3ebe" />
<img width="1600" height="775" alt="image (9)" src="https://github.com/user-attachments/assets/7c5c8c7c-c25b-49ee-b81b-27c9b4e1119f" />


---

## 🎥 Project Demo

A short application walkthrough demonstrating the complete service workflow will be added here.

The demonstration will cover:

- User login and role-based access.
- New service call registration.
- PIN code-based ASC mapping.
- Appointment scheduling.
- Engineer assignment.
- Job card download.
- Location functionality.
- Service call closure.

---

## 👩‍💻 My Contribution

I have worked on the development of STech CRM, contributing to backend and frontend application functionality.

My work includes:

- Python and Flask backend development.
- REST API development and integration.
- React.js frontend development.
- PostgreSQL database operations and SQL queries.
- JWT-based authentication.
- Role-based access control.
- Customer and employee management.
- Service call and appointment workflows.
- PIN code-based ASC mapping and assignment logic.
- Inventory-related application functionality.

This project helped me gain practical exposure to building business applications, implementing role-based workflows, integrating APIs, and managing relational databases.

---

## 🎯 Skills Demonstrated

Python | Flask | React.js | PostgreSQL | SQL | REST APIs | JWT | RBAC | Axios | Full-Stack Development | Business Logic | Database Management

---

## 👩 Author

**Riya Pandey**

BCA Graduate | Python Backend Developer | Software Developer

- GitHub: [Riya Pandey](https://github.com/riya3564)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/riya-pandey-0733a429)

---

⭐ If you find this project interesting, feel free to explore the repository.

**Thank you for visiting STech CRM!**
