<div align="center">
  <h1>🩸 HemoLink — Full-Stack Blood Bank Platform</h1>
  <p><b>An intelligent emergency blood coordination system featuring Spring Boot, React, Dijkstra routing, and Claude AI integration.</b></p>

  <p>
    <a href="https://haemo-link-sable.vercel.app/"><b>View Live Frontend</b></a> • 
    <a href="https://github.com/29-codeee/HemoLink"><b>Explore Repository</b></a>
  </p>
</div>

---

## 🌐 Live URL & Deployment
- **Live Application:** [https://haemo-link-sable.vercel.app/](https://haemo-link-sable.vercel.app/)

---

## 🏗️ Architecture
- **Backend:** Spring Boot 3 + H2 (in-memory) / PostgreSQL + JDBC
- **Frontend:** React + Vite app in `haemolink-frontend/`
- **AI Integration:** Anthropic Claude via secure backend proxy (`POST /api/ai/chat`)

---

## ✨ Key Features & Capabilities
- **Secure Authentication & Roles:** JWT authentication with role-based access control (Admin, Hospital, and Donor permissions enforced on the server).
- **Dijkstra Emergency Routing:** Database-backed hospital network distances processed dynamically for emergency blood requests.
- **Inventory & Hospital Management:** Hospital-specific inventory tracking and capacity targets.
- **Appointment Booking:** Fully integrated donor appointment scheduling system stored in the database.
- **Protected AI Assistant:** Backend proxy architecture ensuring the Anthropic API key is never exposed to the browser.

---

## 🚀 Quick Start Guide

### 1. Start the Backend
```powershell
cd c:\Users\Shreya\OneDrive\Desktop\haemolink_backend_fixed
.\mvnw.cmd spring-boot:run
