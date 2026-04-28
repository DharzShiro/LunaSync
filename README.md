# 🌙 LunaSync

**Smart Apartment Management System (Android)**

LunaSync is a mobile-first apartment management application designed to streamline communication, billing, and daily operations between tenants and administrators through a centralized and real-time platform.

---

## 📌 Overview

LunaSync addresses common challenges in apartment management such as inefficient communication, manual billing processes, and lack of real-time coordination. By leveraging Firebase services, the system enables secure, scalable, and responsive interactions between users.

---

## ✨ Key Features

* **🔐 Secure Authentication**
  Email/Password and Google Sign-In via Firebase Authentication

* **📊 Dashboard**
  Centralized overview of alerts, unpaid bills, and updates

* **💸 Billing Management**
  Track rent, utilities, and payment status

* **🔔 Real-Time Notifications**
  Instant alerts for announcements, schedules, and billing updates

* **💬 Chat System**
  Real-time messaging between tenants and administrators

* **🛠️ Problem Reporting**
  Submit and track maintenance concerns

* **📅 Scheduling System**
  Event reminders (e.g., garbage collection, maintenance)

* **👤 User Profile Management**
  Update personal details and profile images

* **🏢 Role-Based Access Control**
  Separate functionalities for Admin and Tenant users

---

## 🏗️ Architecture

LunaSync follows the **MVVM (Model–View–ViewModel)** architecture pattern to ensure separation of concerns, scalability, and maintainability.

* **Model:** Firebase services (Authentication, Firestore, Storage)
* **View:** Activities, Fragments, XML layouts
* **ViewModel:** Business logic and UI state management

---

## 🧰 Tech Stack

| Category        | Technology                     |
| --------------- | ------------------------------ |
| Language        | Java / Kotlin                  |
| Architecture    | MVVM                           |
| Backend         | Firebase (BaaS)                |
| Database        | Cloud Firestore                |
| Storage         | Firebase Storage               |
| Notifications   | Firebase Cloud Messaging (FCM) |
| UI Framework    | Material Design 3              |
| Image Loading   | Glide                          |
| Background Jobs | WorkManager                    |

---

## 📱 Platform Support

* **Operating System:** Android 7.0 (API 24) and above
* **Recommended:** Android 11+
* **Device Type:** Smartphones (optimized), limited tablet support

---

## 📦 Installation

The application is distributed via APK.

👉 Download the latest version from the **Releases** section:
[LunaSync v1.0 APK](https://github.com/DharzShiro/LunaSync/releases/download/v1.0/LunaSync.apk)

---

## 🚀 Getting Started (Development)

```bash
git clone https://github.com/your-username/LunaSync.git
```

1. Open the project in Android Studio
2. Sync Gradle dependencies
3. Configure Firebase (google-services.json)
4. Run on an emulator or physical device

---

## 🔐 Security & Privacy

* Firebase Authentication for secure login
* Role-Based Access Control (Admin / Tenant)
* Encrypted data transmission via HTTPS
* Secure cloud storage with Firebase

---

## 👥 Project Team

| Role               | Name                     |
| ------------------ | ------------------------ |
| Project Manager    | Erich Lorain de la Cerna |
| Lead Programmer    | Dharyle Dave Clerigo     |
| UI/UX Designer     | Danica Pahanggin         |
| Firebase Developer | Angelou Pestanas         |

---

## 📅 Release Information

**Version:** 1.0
**Release Date:** May 2026
**Status:** Initial Stable Release

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 📌 Notes

* This project is **Android-only** (no iOS/web version)
* Designed for **small to medium apartment communities**
* Focused on **real-time communication and operational efficiency**

---

## 📬 Contact

For inquiries or collaboration, please reach out through GitHub or the project contributors.
