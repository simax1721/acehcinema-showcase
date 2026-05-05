# 🎬 Aceh Cinema

A web-based movie platform for local Aceh content with a rental-based streaming system.

---

## 🌐 Overview

Aceh Cinema is a web platform that allows users to browse, rent, and watch movies online.

The system is split into two main parts:

- **Frontend (acehcinema.com)** → User-facing platform  
- **Backend API (api.acehcinema.com)** → Core system & business logic  

---

## ⚙️ My Role

**Fullstack Developer (Backend-focused)**

- Designed and built the backend system  
- Developed REST API for frontend integration  
- Implemented authentication system (manual & Google login)  
- Integrated payment gateway (Midtrans)  
- Built admin dashboard for content management  
- Managed database structure and business logic  

---

## 🧠 Core Features

### 👤 User Side
- User registration & authentication (Google login supported)  
- Browse movie catalog  
- Add movies to favorites  
- Rent movies with 24-hour access  
- Watch movies via embedded streaming  

---

### 🛠️ Admin Side
- Movie content management (CRUD)  
- User management  
- Transaction monitoring  
- Dashboard system  

---

## 💳 Payment System

- Integrated with **Midtrans** for handling payments  
- Rental system: users can access a movie for **24 hours after payment**  
- Payment status is validated through backend API  

---

## 🎥 Video Streaming Architecture

- Video content is **not stored locally**  
- Integrated with **Dacast** for video hosting & streaming  

**Reason:**
> Storing video files directly on the server is not scalable due to storage limitations.

---

## 🧱 Tech Stack

**Frontend:**
- JavaScript / React, Bootstrap5

**Backend:**
- Laravel

**Database:**
- MySQL

**Services:**
- Midtrans (Payment Gateway)  
- Dacast (Video Streaming)  

---

## 🧩 System Architecture

Frontend → Backend API → Payment Gateway / Video Provider

- Frontend communicates with backend via REST API  
- Backend handles authentication, payment, and data processing  
- External services used for payment and video delivery  

---

## 🚧 Notes

This repository is a **showcase only**.

The actual production code is private due to client/project restrictions.

---

## 📌 Highlight

- Real-world production system  
- Payment integration (Midtrans)  
- Scalable streaming approach using third-party service  
- Backend-driven architecture  

---

## 📷 Screenshots

### Frontend

<img src="assets/front-1.png">
<img src="assets/front-2.png">
<img src="assets/front-3.png">
<img src="assets/front-4.png">

### Backend

<img src="assets/back-1.png">
<img src="assets/back-2.png">
<img src="assets/back-3.png">
<img src="assets/back-4.png">
<img src="assets/back-5.png">

---

## 🚀 Status

In Progress & used in production