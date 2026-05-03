# 📄 Resume Analyzer

[![Live App](https://img.shields.io/badge/Live-App-brightgreen)](https://resume-analyser-kp0f.onrender.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.x-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Gemini AI](https://img.shields.io/badge/Gemini-AI-8E75B2?logo=google&logoColor=white)](https://ai.google.dev/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

> An AI-powered full-stack web application that analyzes resumes, extracts skills, evaluates content quality, provides actionable improvement suggestions, and surfaces relevant job opportunities — all in one place.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Solution](#-solution)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Use Cases](#-use-cases)
- [Scope](#-scope)
- [Screenshots](#-screenshots)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Running the App](#running-the-app)
- [Frontend Development](#-frontend-development)
- [Deployment](#-deployment)
- [Project Structure](#-project-structure)
- [Extending the Project](#-extending-the-project)
- [Known Limitations](#-known-limitations)
- [Disclaimer](#-disclaimer)

---

## 🔍 Overview

**Resume Analyzer** is a full-stack web application that leverages Google Gemini AI to provide intelligent, structured feedback on uploaded resumes. It identifies skills, scores resume quality, highlights weaknesses, and recommends relevant job listings — helping job seekers craft stronger applications with confidence.

The application includes a complete authentication system with Google OAuth2 sign-in, email verification, and password reset functionality.

---

## 🚩 Problem Statement

Job seekers often struggle with:

- **Poor resume quality** — not knowing what recruiters or ATS (Applicant Tracking Systems) look for.
- **Lack of feedback** — no affordable, immediate, expert-level review available.
- **Skill blind spots** — difficulty identifying which skills are missing for their target roles.
- **Job discovery** — no direct bridge between resume content and matching job opportunities.

---

## ✅ Solution

Resume Analyzer solves this by providing:

1. **AI-driven resume analysis** using Google Gemini, offering instant, structured feedback.
2. **Skill extraction** to clearly surface what the candidate brings to the table.
3. **Resume scoring and evaluation** with clear criteria for improvement.
4. **Actionable suggestions** tailored to the individual resume content.
5. **Job recommendations** via Adzuna API, matching extracted skills to live job postings.
6. **Secure authentication** with Google OAuth2, email verification, and password reset.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📤 Resume Upload | Upload PDF resumes for analysis |
| 🤖 AI Analysis | Skill extraction, scoring, and suggestions via Gemini AI |
| 💼 Job Suggestions | Live job listings matched to resume skills via Adzuna API |
| 🔐 Authentication | Secure login with email/password or Google OAuth2 |
| 📧 Email Verification | Account verification via Brevo mail service |
| 🔑 Password Reset | Secure password reset flow via email |
| 📱 Responsive UI | Clean, mobile-friendly React frontend |

---

## 🛠 Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React.js | UI framework |
| HTML5 / CSS3 | Markup and styling |
| Vite | Development and build tooling |

### Backend
| Technology | Purpose |
|---|---|
| Spring Boot | REST API and server-side logic |
| Spring Security | Authentication and authorization |
| Spring OAuth2 Client | Google Sign-In integration |
| Maven | Dependency and build management |

### Database
| Technology | Purpose |
|---|---|
| MySQL | Relational data storage (users, sessions) |

### External APIs & Services
| Service | Purpose |
|---|---|
| Google Gemini AI | Resume analysis, skill extraction, scoring |
| Google OAuth2 (GCP) | Social login |
| Brevo (Sendinblue) | Transactional email (verification, password reset) |
| Adzuna API | Real-time job listing recommendations |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        Client                           │
│              React SPA (served by Spring Boot)          │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTP/REST
┌──────────────────────────▼──────────────────────────────┐
│                   Spring Boot Backend                   │
│                                                         │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Auth Layer │  │  AppService  │  │  MailService  │  │
│  │ (OAuth2 +   │  │ (AI Analysis │  │  (Brevo API)  │  │
│  │  JWT/Session│  │  + Adzuna)   │  │               │  │
│  └─────────────┘  └──────┬───────┘  └───────────────┘  │
│                          │                              │
└──────────────────────────┼──────────────────────────────┘
                           │
         ┌─────────────────┼──────────────────┐
         │                 │                  │
┌────────▼──────┐  ┌───────▼──────┐  ┌────────▼──────┐
│  Google Gemini│  │  Adzuna API  │  │     MySQL     │
│  (AI Analysis)│  │ (Job Listings│  │  (User Data)  │
└───────────────┘  └──────────────┘  └───────────────┘
```

---

## 🎯 Use Cases

### 1. Fresh Graduate / Entry-Level Job Seeker
Upload a resume to discover missing skills, get a quality score, and receive suggestions on how to improve formatting and content before applying.

### 2. Experienced Professional Transitioning Roles
Identify transferable skills recognized by AI and get job suggestions aligned with those skills in a new domain.

### 3. Career Counselors / Placement Cells
Use as a tool to provide quick, AI-backed resume reviews to students or clients at scale.

### 4. Recruiters (Internal Tooling Extension)
Adapt the project to batch-screen resumes by integrating bulk upload capabilities.

---

## 📐 Scope

### Current Scope
- Single resume upload and analysis per session
- Skill extraction and resume quality scoring
- Improvement recommendations generated by Gemini AI
- Job listing recommendations based on extracted skills
- Full authentication flow: register, verify email, login, reset password, Google Sign-In

### Out of Scope (Current Version)
- Bulk/batch resume processing
- Direct ATS integration
- Resume builder or editor
- Multi-language resume support
- Comparison between multiple resumes

### Future Enhancements
- [ ] Support for multiple AI providers (OpenAI, Claude, etc.)
- [ ] Resume versioning and history
- [ ] Cover letter generation
- [ ] ATS compatibility scoring
- [ ] Admin dashboard for analytics

---

## 📸 Screenshots

<p align="center">
  <img width="30%" src="https://github.com/user-attachments/assets/df7bb0c1-1f10-478d-b8c9-c2b1bf2369f4" />
  <img width="30%" src="https://github.com/user-attachments/assets/1c65a0cc-c915-4103-a7fe-30a975639ab0" />
  <img width="30%" src="https://github.com/user-attachments/assets/b8ca21ad-7c2f-470d-ad5d-73119b8fd9f1" />
</p>
<p align="center">
  <img width="30%" src="https://github.com/user-attachments/assets/3f945bf1-84dd-4052-9c65-709f512ae0a4" />
  <img width="30%" src="https://github.com/user-attachments/assets/d04af8b7-4e12-4948-94c6-3b1f15340180" />
  <img width="30%" src="https://github.com/user-attachments/assets/a0c6f513-2108-41c8-98b5-91e86d27d398" />
</p>

---

## 🚀 Getting Started

### Prerequisites

Ensure the following are installed on your machine:

- Java 17+
- Node.js 18+ and npm
- MySQL 8.x
- Maven 3.8+
- An IDE: IntelliJ IDEA or Eclipse (recommended)

You will also need API credentials for:
- [Google Cloud Platform](https://console.cloud.google.com/) — OAuth2 Client ID & Secret
- [Google Gemini AI](https://ai.google.dev/) — Gemini API Key
- [Brevo](https://www.brevo.com/) — Transactional Email API Key
- [Adzuna](https://developer.adzuna.com/) — App ID & API Key

---

### Installation

```bash
# Clone the repository
git clone https://github.com/Mohamed-Imran-12/Resume-Analyser.git
cd Resume-Analyser
```

Open the project in IntelliJ IDEA or Eclipse and allow Maven to resolve dependencies via `pom.xml`.

---

### Configuration

Create or update `src/main/resources/application.properties` with the following:

```properties
# ── Database ──────────────────────────────────────────────
spring.datasource.url=jdbc:mysql://localhost:3306/resume_analyser
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
spring.jpa.hibernate.ddl-auto=update

# ── Google OAuth2 (Sign-In with Google) ───────────────────
spring.security.oauth2.client.registration.google.client-id=YOUR_GCP_CLIENT_ID
spring.security.oauth2.client.registration.google.client-secret=YOUR_GCP_CLIENT_SECRET

# ── Google Gemini AI ──────────────────────────────────────
genKey=YOUR_GEMINI_API_KEY

# ── Brevo Mail Service ────────────────────────────────────
apiKey=YOUR_BREVO_API_KEY

# ── Adzuna Job API ────────────────────────────────────────
application-id=YOUR_ADZUNA_APP_ID
application-api-key=YOUR_ADZUNA_API_KEY
```

> ⚠️ Never commit real credentials to version control. Use environment variables or a secrets manager in production.

---

### Running the App

#### Backend

Run `ResumeAnalyserApplication.java` from your IDE, or via Maven:

```bash
mvn spring-boot:run
```

#### Open in Browser

```
http://localhost:8080/
```

The React frontend is served as static files by the Spring Boot backend.

---

## 💻 Frontend Development

To develop and modify the frontend UI independently:

```bash
# Navigate to frontend source
cd "frontend src"

# Install dependencies
npm install

# Start development server
npm run dev
```

The dev server runs separately from the backend. API calls during development may require CORS configuration or a proxy setup in Vite.

### Building for Production

```bash
cd "frontend src"
npm run build
```

After building, update the backend static files:

1. Delete old files in `src/main/resources/static/` (except the `templates/` folder)
2. Copy all files from `frontend src/dist/` into `src/main/resources/static/`

Expected static directory structure:

```
static/
├── assets/
│   ├── *.css
│   └── *.js
├── index.html
└── templates/        ← Email templates (do not delete)
    ├── verify-email.html
    └── reset-password.html
```

---

## ☁️ Deployment

The application is deployed on [Render](https://render.com/).

**Live URL:** [https://resume-analyser-kp0f.onrender.com/](https://resume-analyser-kp0f.onrender.com/)

For self-hosting, package the application as a JAR:

```bash
mvn clean package -DskipTests
java -jar target/resume-analyser-*.jar
```

Ensure all environment variables / `application.properties` credentials are configured in your deployment environment.

---

## 📁 Project Structure

```
Resume-Analyser/
├── src/
│   └── main/
│       ├── java/com/example/resumeanalyser/
│       │   ├── ResumeAnalyserApplication.java   # Entry point
│       │   ├── controller/                      # REST controllers
│       │   ├── service/
│       │   │   ├── appservice.java              # AI & Adzuna logic
│       │   │   └── mailservice.java             # Email logic
│       │   ├── model/                           # JPA entities
│       │   ├── repository/                      # Spring Data repos
│       │   └── config/                          # Security & OAuth config
│       └── resources/
│           ├── application.properties
│           └── static/                          # React production build
│               ├── assets/
│               ├── index.html
│               └── templates/                   # Email HTML templates
├── frontend src/
│   ├── src/                                     # React source files
│   ├── public/
│   ├── package.json
│   └── vite.config.js
└── pom.xml
```

---

## 🔧 Extending the Project

### Switching AI Provider

All AI logic is contained in `appservice.java`. To use a different provider (e.g., OpenAI, Anthropic Claude):

1. Replace the Gemini API call with the new provider's SDK or REST call.
2. Update the prompt structure if needed.
3. Update `application.properties` with the new API key.

### Switching Mail Provider

All mail logic is in `mailservice.java`. To use a different provider (e.g., SendGrid, AWS SES):

1. Replace the Brevo API call with the new provider's SDK.
2. Update `application.properties` accordingly.

---

## ⚠️ Known Limitations

- AI analysis quality depends on Gemini model availability and prompt quality. If the configured model is deprecated, update the model identifier in `appservice.java`.
- Email functionality is tightly coupled to Brevo's API format.
- The app currently supports English-language resumes only.
- AI-generated suggestions are non-deterministic and may vary between runs.

---

## 📜 Disclaimer

This project is developed for **learning and demonstration purposes**. AI analysis results may vary and should **not** be considered professional career advice. Always consult a qualified career counselor for personalized guidance.

---

<p align="center">Made with ❤️ by <a href="https://github.com/Mohamed-Imran-12">Mohamed Imran</a></p>
