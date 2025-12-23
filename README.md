# 🎓 Smart College Event Manager with QR-Based Attendance

A **Python-based College Event Management System** that allows students to register for events, generates **unique QR codes** for each registration, and enables **secure attendance tracking** using real-time QR code scanning.

This system supports:

* 📝 Online event registration
* 🆔 Unique QR code generation
* 📸 Webcam-based attendance scanning
* 🗄️ MySQL database integration
* 🔐 Duplicate & fake attendance prevention
* ⚡ Fast and automated event handling

---

## 📌 Project Overview

Managing college events manually is time-consuming and error-prone.
This project automates the **entire event workflow** from registration to attendance marking.

The system works by:

1. Collecting student details via web forms
2. Generating a **unique registration ID**
3. Creating a **QR code** linked to the student and event
4. Scanning QR codes at event entry
5. Automatically marking attendance in the database

---

## 🎯 Key Objectives

* Eliminate manual attendance sheets
* Prevent duplicate or fake attendance
* Automate event registration
* Provide real-time attendance updates
* Improve efficiency during college events
* Ensure secure and reliable data storage

---

## 🧠 Core Concepts Used

| Concept | Purpose                           |
| ------- | --------------------------------- |
| Flask   | Web application backend           |
| MySQL   | Persistent data storage           |
| UUID    | Unique registration ID generation |
| QR Code | Secure attendance verification    |
| OpenCV  | Webcam access for scanning        |
| Pyzbar  | QR code decoding                  |

---

## 🏗️ System Architecture

```
Student Registration Form
          ↓
Unique UUID Generation
          ↓
QR Code Creation
          ↓
QR Display to Student
          ↓
Webcam QR Scan at Event
          ↓
Database Attendance Update
```

---

## 🔄 Registration Workflow

1. Student opens registration page
2. Enters name, phone number, email, and event
3. Server generates a **UUID**
4. Details are stored in MySQL database
5. A **QR code** is generated and displayed
6. Student uses the QR code for event entry

---

## 📸 Attendance Workflow

1. Organizer opens QR scanner script
2. Webcam scans student QR code
3. QR data is decoded
4. Registration ID & event name are validated
5. Attendance is marked **Present**
6. Duplicate scans are rejected

---

## 🗄️ Database Schema (Registrations Table)

| Column     | Description                   |
| ---------- | ----------------------------- |
| id         | Unique registration ID (UUID) |
| name       | Student name                  |
| phone_no   | Contact number                |
| email      | Student email                 |
| event      | Event name                    |
| attendance | Present / Absent              |
| awards     | Optional awards field         |

---

## 🔐 Security Features

✔ Unique UUID for every registration
✔ QR codes valid for **specific events only**
✔ Duplicate attendance prevention
✔ Database validation before marking presence

---

## ⚙️ Technology Stack

### Backend

* 🐍 Python
* 🌐 Flask
* 🗄️ MySQL

### QR & Scanning

* 📷 OpenCV
* 🔍 Pyzbar
* 🧾 qrcode library

### Frontend

* 🖥️ HTML
* 🎨 CSS (basic)

---

## 🛠️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/smart-college-event-manager.git
cd smart-college-event-manager
```

### 2️⃣ Install Dependencies

```bash
pip install flask mysql-connector-python qrcode opencv-python pyzbar
```

### 3️⃣ Setup MySQL Database

```sql
CREATE DATABASE EventManager;
USE EventManager;

CREATE TABLE Registrations (
    id VARCHAR(255) PRIMARY KEY,
    name VARCHAR(100),
    phone_no VARCHAR(20),
    email VARCHAR(100),
    event VARCHAR(100),
    attendance VARCHAR(20),
    awards VARCHAR(100)
);
```

### 4️⃣ Run Server

```bash
python app.py
```

### 5️⃣ Run Scanner

```bash
python scanner.py
```

---

## 📂 Project Structure

```
├── app.py
├── scanner.py
├── templates/
│   ├── index.html
│   ├── events.html
│   ├── signup.html
│   ├── login.html
│   └── success.html
├── static/
│   └── qrcodes/
├── requirements.txt
└── README.md
```

---

## ⚠️ Limitations

* Requires webcam for scanning
* Single-event scan per execution
* No user authentication module
* Designed for small to medium events

---

## 🚀 Future Enhancements

* Admin dashboard
* Multi-event scanning
* Attendance reports export (CSV/PDF)
* Email QR delivery
* Mobile scanning app
* Authentication & role management

---

## 🎓 Academic Relevance

This project is suitable for:

* DBMS Mini Project
* Python Web Application Project
* College Event Automation System
* Resume & Interview Demonstration

---

## 👨‍💻 Author

**Benny Christiyan**
B.Tech Computer Science & Engineering