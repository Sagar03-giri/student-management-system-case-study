# Student Management System (Java EE)

A full-stack, role-based **Student Management System** built using **Java EE (Servlets & JSP)**, **JDBC**, and **MySQL**, designed to streamline academic administration, attendance tracking, marks management, and fee receipt generation.

> **Source Code Access:** Full source code is maintained in a private repository ([`student-management-system`](https://github.com/Sagar03-giri/student-management-system)) to protect portfolio integrity and is available upon request during technical interviews.

---

## Key Features

### Admin Module
- **Student Lifecycle Management:** Add, update, view, and remove student records with input validation.
- **Attendance & Marks Management:** Record daily student attendance and subject-wise examination marks.
- **Fee Collection & UUID Receipt Generation:** Record student fee payments and automatically generate unique **UUID-based Receipt IDs** for transaction tracking.
- **Notice Board Management:** Publish and delete campus-wide announcements visible to students in real time.

### Student Module
- **Role-Based Authentication:** Secure session-based login and password update workflow.
- **Personal Academic Dashboard:** View attendance records, subject-wise marks, fee payment history, and active notices.
- **Printable Fee Receipts:** Dedicated print-friendly receipt layout (`@media print` CSS + JS print trigger) for downloading or printing official fee receipts directly from the dashboard.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java, Servlets, JSP, JDBC |
| **Database** | MySQL (`mysql-connector-java`) |
| **Frontend** | HTML5, CSS3 (Print Media Queries), JavaScript |
| **Server & Tools** | Apache Tomcat 9.0, Eclipse IDE, Git & GitHub |

---

## Architecture & Project Structure

Follows a clean **MVC (Model–View–Controller) + DAO** pattern:

- **`com.sms.model`** — POJO entities (`Student`, `User`, `Attendance`, `Mark`, `FeePayment`, `Notice`)
- **`com.sms.dao`** — JDBC Data Access Objects (`StudentDAO`, `UserDAO`, `AttendanceDAO`, `MarkDAO`, `FeePaymentDAO`, `NoticeDAO`, `DBConnection`)
- **`com.sms.controller`** — HttpServlets handling routing, business logic, and session validation (`LoginServlet`, `AdminDashboardServlet`, `StudentDashboardServlet`, `RecordFeeServlet`, `MarkAttendanceServlet`, `AddMarksServlet`, etc.)
- **`webapp/`** — Role-specific JSP views (`login.jsp`, `adminDashboard.jsp`, `studentDashboard.jsp`, `editStudent.jsp`)

---

## Application Screenshots

### 1. Role-Based Login Page
![Login Page](Login.png)

### 2. Admin Dashboard
![Admin Dashboard](Admin_dash.png)

### 3. Student Management (Admin View)
![Admin Student Management](Admin_student.png)

### 4. Student Attendance & Academic View
![Student Attendance](Student_attendece.png)

### 5. Password Update Workflow
![Change Password](Change_pass.png)
