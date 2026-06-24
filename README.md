# Student Portal - Angular Assignment

## 📌 Project Overview

Student Portal is a simple Angular application developed as part of the Week 5 Angular Basics assignment. The application demonstrates Angular concepts such as reusable components, routing, forms, and service-based data sharing.

Users can view student information and add new students through a user-friendly interface.

---

## 🎯 Assignment Objectives

* Build a Student Portal using Angular
* Create reusable components
* Implement routing and forms
* Use services for data sharing
* Follow clean coding standards and proper documentation

---

## 🚀 Features

* Home Page
* Navigation Bar
* Student List Management
* Add Student Form
* Form Validation
* Angular Routing
* Service-Based Data Sharing
* TypeScript Interface for Student Model
* Responsive and Clean UI

---

## 🛠️ Technologies Used

* Angular 20
* TypeScript
* HTML5
* CSS3

---

## 📂 Project Structure

```text
src
 └── app
      ├── app.ts
      ├── app.html
      ├── app.routes.ts
      ├── app.config.ts
      │
      ├── models
      │    └── student.ts
      │
      ├── services
      │    └── student.service.ts
      │
      └── components
           ├── navbar
           ├── home
           ├── student-list
           └── add-student
```

---

## 🧩 Components

### Navbar Component

Provides navigation links to different pages of the application.

### Home Component

Displays the welcome page of the Student Portal.

### Student List Component

Displays all student records in a table format.

### Add Student Component

Allows users to add new students using a form.

---

## 🔄 Routing

The application uses Angular Routing for navigation.

| Route        | Component    |
| ------------ | ------------ |
| /            | Home         |
| /students    | Student List |
| /add-student | Add Student  |

---

## 📋 Form Validation

The Add Student form includes:

* Required field validation
* Email format validation
* Disabled submit button for invalid forms

---

## 🔧 Service Layer

### Student Service

The Student Service is used for:

* Retrieving student data
* Adding new students
* Sharing data between components

Methods:

* `getStudents()`
* `addStudent()`

---

## 📦 Installation & Setup

### Clone Repository

```bash
git clone <repository-url>
```

### Navigate to Project

```bash
cd student-portal
```

### Install Dependencies

```bash
npm install
```

### Run Application

```bash
ng serve
```

### Open Browser

```text
http://localhost:4200
```

---

## ✅ Assignment Requirements Covered

* Student Portal Application
* Reusable Components
* Angular Routing
* Forms Implementation
* Service-Based Data Sharing
* Clean Code Structure
* Documentation with README

---


