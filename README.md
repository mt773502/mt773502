# Hi, I'm MT 👋

**Full-Stack & Cloud Developer** — I build production-grade web, mobile, and cloud-native systems, from React/React Native frontends to containerized microservices running on Kubernetes.

I work comfortably across the whole stack: modern JavaScript/TypeScript frontends, Node.js and Express APIs, PostgreSQL/Redis data layers, and AWS/GCP infrastructure with Docker, Kubernetes, and CI/CD. I also enjoy lower-level systems work — operating systems, computer architecture, and embedded development.

📫 **Get in touch:** [mt773502@gmail.com](mailto:mt773502@gmail.com)

---

## 🛠️ Tech Stack

**Languages**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)

**Frontend & Mobile**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=for-the-badge&logo=mui&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**Integrations:** Stripe · Twilio · Cloudinary · Google OAuth · AWS S3 / SQS / RDS / EKS / ECR / ElastiCache

---

## 🚀 Featured Projects

> Source code for these projects is kept private. Descriptions, architecture, and live demos are provided below — happy to walk through the code on request.

### ☁️ Cloud-Native Social Platform (Microservices)
A distributed social-media backend split into independent, containerized microservices communicating through an event-driven pipeline.
- **Auth Service** — stateless JWT authentication, bcrypt password hashing, PostgreSQL, load-tested with **k6** (50 concurrent users, 2,745 requests, 0 failures).
- **Post Service** — post creation and follow-graph management, publishing fan-out events to **AWS SQS**.
- **Feed Service** — consumes SQS events to build per-user feeds in **Redis**, with idempotent event handling.
- **Infrastructure:** Docker · **Kubernetes on AWS EKS** (multi-replica) · AWS RDS · ElastiCache · SQS · ECR · **GitHub Actions CI/CD** (auto build → push → deploy).

`Node.js` `Express` `PostgreSQL` `Redis` `AWS EKS` `SQS` `Docker` `Kubernetes` `k6`

<!-- LIVE DEMO: add URL here if deployed -->

### 🎓 Education SaaS Platform
A full education platform for managing schools, students, exams, documents, videos, and notifications — spanning **two React web apps and a mobile app** on a shared backend.
- Teacher/admin dashboard and a student-facing app (React + Vite).
- **Expo React Native** mobile app with push notifications.
- OMR auto-grading, drag-and-drop content ordering, server-rendered reporting charts.
- Media on **AWS S3 + Cloudinary**, payments via **Stripe**, sign-in via **Google OAuth**.

`React` `React Native` `Expo` `Node.js` `Express` `AWS S3` `Cloudinary` `Stripe`

<!-- LIVE DEMO: add URL here -->

### 💬 Full-Stack Realtime Web App (Reem)
A TypeScript monorepo pairing a React 19 frontend with a realtime Express + TypeScript backend.
- Realtime features over **Socket.IO**, JWT auth, email (Nodemailer) and SMS (**Twilio**) notifications.
- **Neon (PostgreSQL)** database, S3/Cloudinary uploads, Stripe payments, Chart.js dashboards.

`React 19` `TypeScript` `Express` `Socket.IO` `Neon Postgres` `Twilio` `Stripe`

<!-- LIVE DEMO: add URL here -->

### 🖥️ MT ICT Platform
A full-stack platform with a JavaScript/TypeScript frontend and a Python backend, containerized with Docker and deployed to Google Cloud.

`TypeScript` `JavaScript` `Python` `Docker` `Google Cloud`

<!-- LIVE DEMO: add URL here -->

### 🐳 Multi-Service Containerization
A hands-on DevOps project containerizing a multi-service app with Docker Compose: **React** frontend, **Go** backend API, **Redis** cache, **PostgreSQL**, and **Nginx** reverse proxy — all orchestrated together.

`Docker Compose` `React` `Go` `Redis` `PostgreSQL` `Nginx`

▶️ **[Video Demo](https://youtu.be/SA1SmunHths)**

### ⚙️ Pipelined Von Neumann Processor (VHDL)
A 5-stage pipelined processor (fetch → decode → execute → memory → writeback) implemented in **VHDL**, complete with pipeline registers, a custom **Python assembler**, and a full testbench suite.

`VHDL` `Computer Architecture` `Python`

---

## 👥 Collaborative / Team Projects

Academic and team projects I contributed to as part of a group:

- **OS Scheduler & Memory Allocator** *(C)* — simulation of an operating-system scheduler (SJF, HPF, Round Robin, MLFQ) with a Buddy-System memory allocator. *Cairo University, Faculty of Engineering.*
- **Embedded ESP32 System** *(C / C++)* — embedded firmware for the ESP32 using PlatformIO, with a finite-state-machine control design.
- **Database Application** *(C# / .NET)* — a desktop database management application.

---

## 📊 GitHub Stats

![MT's GitHub stats](https://github-readme-stats.vercel.app/api?username=mt773502&show_icons=true&hide_border=true&count_private=true)

---

📬 **Open to freelance and contract work.** Reach me at **[mt773502@gmail.com](mailto:mt773502@gmail.com)**.
