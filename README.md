# AyurSutra – Panchakarma Patient Management & Therapy Scheduling Platform

**Problem Statement ID:** 25023
**Theme:** MedTech / BioTech / HealthTech
**Organization:** Ministry of Ayush
**Department:** All India Institute of Ayurveda (AIIA)

---

## 🌿 Overview

**AyurSutra** is a cloud-based **PaaS platform** designed to digitally transform Panchakarma centers by automating therapy scheduling, patient management, notifications, and therapy tracking—while preserving the authenticity of Ayurvedic practices.

The platform solves key operational challenges such as manual scheduling, inconsistent therapy quality, no-shows, and limited patient engagement, and enables **scalable, standardized, and patient-centric Panchakarma care** across India and globally.

---

## Goals

* Digitize Panchakarma therapy scheduling and documentation
* Standardize therapy workflows across multiple centers
* Improve patient compliance using reminders and notifications
* Enable real-time therapy progress tracking
* Support scalability through a multi-tenant architecture
* Integrate AI, analytics, and DevOps best practices

---

## Core Features

* Automated therapy scheduling system
* Pre-procedure & post-procedure notifications
* Doctor & therapist schedule management
* Patient portal (web & mobile responsive)
* Token-based appointment system (no fixed time dependency)
* Multi-center (multi-tenant) support
* Role-based access control (Admin, Doctor, Center admin, Patient)

---

## Innovative Features

1. **Near Field Communication (NFC) / QR Code Check-In**

   * A card to which will help center admin to mark attendance of a patient for the therapy days to track therapy.
   * Quick patient check-in & portal access
   * Patient need to make the card for his/her daily entry in the therapy sesion by which his/her attendance gets marked also by scanning it, the canter admin panel will show the metrics and info of specific patient.

2. **AI Voice Agent**

   * Voice-based Panchakarma to automate the process the booking therapy, inquiry handling, and cover the gaps for the patient which are not much technically awared.
   * For the critical issues which can't be handled by the AI Voice Assistant the call will be forwarded to the customer support of the specific center.

3. **AI-Based Therapy Recommendation**
   **Inputs:**

   * Symptoms
   * Health goals
   * Medical history
   * Body type (Vata / Pitta / Kapha)

   **Outputs:**

   * Recommended Panchakarma plan
   * Daily routine & dietary suggestions

4. **Dosha Bot**

   * Conversational AI for Ayurvedic guidance

5. **Visualization & Tracking**

   * Therapy progress line
   * Recovery milestones and wellness score
   * Patient feedbacks for rating center

6. **Medicine / Herb Reminder System**

7. **Twilio Notifications**

8. **Multilingual Support** (English, Hindi, Regional languages)

---

## 🔔 Notification System

Notifications are sent via:

* In-App
* SMS
* Email (According to the patient's preferences he/she sets)

**Triggers:**

* Pre-procedure precautions
* Post-procedure care instructions
* Therapy reminders
* Doctor & therapy schedule updates
* Medicine reminders

---

## Smart Appointment Handling (Edge-Case Driven Design)

### Problem

* Fixed time slots lead to wasted capacity due to no-shows
* Doctor rating bias causes uneven workload
* Manual Entry of patients

### Solution: Token-Based Queue System ⭐

* Patient selects **date only**
* System assigns a **token number**
* Real-time queue updates
* Supports walk-ins & emergencies

**Benefits:**

* No favoritism toward highly-rated doctors
* Balanced doctor workload
* Reduced no-shows
* Flexible therapy durations

### Additional Strategies Supported

* Small refundable booking deposit
* OTP-verified bookings
* Same-day / next-day bookings
* Approximate time windows (Morning / Afternoon / Evening)

---

## System Architecture

* **Frontend:** React (Vite) – Website and WebApp UI
* **Backend:** Node.js / Express
* **Database:** MongoDB
* **Auth:** JWT
* **Notifications:** Twilio (SMS), Email Service
* **AI Layer:** Recommendation engine & Voice bot

---

## ☁️ DevOps & Scalability

* Dockerized services
* CI/CD pipelines
* Kubernetes orchestration
* Monitoring with Prometheus & Grafana
* Google Analytics for:

  * User behavior
  * Traffic
  * Uptime & downtime

Future roadmap includes migration from **Monolithic → Microservices architecture**.

---

## 📱 Mobile Patient App

* Responsive web app (PWA-ready)
* Future native Android / iOS support
* Appointment tracking
* Notifications & reminders
* Therapy feedback submission

---

## ⚙️ Tech Stack

| Layer         | Technology                       |
| ------------- | -------------------------------- |
| Frontend      | React + Vite + JavaScript        |
| Backend       | Node.js + Express                |
| Database      | MongoDB                          |
| Notifications | Twilio, Email                    |
| DevOps        | Docker, Kubernetes               |
| Analytics     | Google Analytics                 |
| AI            | Recommendation Engine, Voice Bot |

---

## ▶️ Getting Started

### 📦 Prerequisites

* Node.js (>= 18)
* npm / yarn
* Docker (optional)

---

### ▶️ Start Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend will start at:

```
http://localhost:5173
```

---

### ▶️ Start Backend

```bash
cd backend
npm install cloudinary@1.37.2
npm install multer-storage-cloudinary
npm install
npm run dev
```

Backend will start at:

```
http://localhost:5000
```

---

## 🔐 Environment Variables

Create a `.env` file in frontend:
```env
VITE_API_URL=

VITE_RAZORPAY_KEY_ID=
```

Create a `.env` file in backend:

```env
# JWT Key
JWT_KEY=

# Mongo URL
MONGO_URL=

# Nodemailer Keys
HOST=
SERVICE=
EMAIL_PORT=
SECURE=
USER=
PASS=

# Cloudinary Keys
CLOUDINARY_KEY=
CLOUDINARY_SECRET=
CLOUDINARY_NAME=

TWILIO_SID=
TWILIO_AUTH=
TWILIO_NUMBER=

# Razorpay  
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
```

---

## 🌐 Live Deployment

* **Frontend Live URL:** *ayursutra.online*
* **Backend API URL:** *Coming Soon*
* **Demo Credentials:** *To be added*

---

## 🧪 Future Enhancements

* Subscription billing for centers
* Advanced AI outcome prediction

---

## 🤝 Contributors

* Team AyurSutra

---

## 📜 License

This project is developed for innovation purposes under the **Ministry of Ayush** initiative.

---

✨ *AyurSutra bridges ancient Ayurveda with modern digital healthcare.*
