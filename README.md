# SmartCampus – Campus Complaint Management System

## 📌 Project Overview
SmartCampus is a web-based campus complaint management system designed to help students submit, track, and manage campus-related complaints efficiently. It provides separate dashboards for students and administrators to improve complaint handling and monitoring.

## 🚀 Features

### 👨‍🎓 Student Module
- Student registration and login.
- Submit complaints with category and description.
- Upload complaint images.
- Add manual location details and optional GPS location.
- Track complaint status and view complaint history.
- Receive warnings for potentially duplicate unresolved complaints.
- Update profile and change password.

### 🛠️ Admin Module
- Secure admin login and dashboard.
- View and manage submitted complaints.
- Monitor pending and in-progress complaints.
- Update complaint status.
- View complaint images and location details.
- Access GPS coordinates and complaint locations through OpenStreetMap.
- View complaint statistics.

### ⚙️ Additional Functionality
- Rule-based duplicate complaint detection.
- Keyword-based complaint priority classification (High, Medium, Low).
- GPS-based location tracking.
- OpenStreetMap integration for location visualization.

## 🧰 Technologies Used

| Category | Technologies |
|---|---|
| Backend | Java, Jakarta Servlets |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| Server | Apache Tomcat |
| API | Fetch API |
| Maps | OpenStreetMap |
| Connectivity | MySQL Connector/J, Browser Geolocation API |

## 🔄 System Workflow

1. Students register and log in to the application.
2. Students submit complaints with relevant details and optional location information.
3. The system checks for potentially duplicate unresolved complaints.
4. Complaints are assigned a priority based on predefined rules.
5. Administrators review complaints and update their status.
6. Students track the progress of their complaints through their dashboard.

## 🎯 Project Objective
To provide a centralized digital platform that simplifies campus complaint management, improves communication between students and administrators, and enables efficient complaint tracking.

