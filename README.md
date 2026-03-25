# 🎓 MyUstaadAI — AI-Powered Learning Platform

> **Live at [myustaadai.com](https://myustaadai.com)** · Built solo, end-to-end · Serving 1,000+ daily users

[![Live](https://img.shields.io/badge/Status-Live_in_Production-22C55E?style=for-the-badge)](https://myustaadai.com)
[![Django](https://img.shields.io/badge/Backend-Django_REST_Framework-092E20?style=for-the-badge&logo=django)](https://www.djangoproject.com/)
[![React](https://img.shields.io/badge/Frontend-React.js_+_Vite-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org/)
[![LangChain](https://img.shields.io/badge/AI-LangChain_+_GPT--4-1C3C3C?style=for-the-badge)](https://langchain.com/)
[![Docker](https://img.shields.io/badge/DevOps-Docker_+_Nginx-2496ED?style=for-the-badge&logo=docker)](https://docker.com/)

---

## 🧠 What Is MyUstaadAI?

MyUstaadAI is a full-featured AI-powered EdTech platform that connects students with an intelligent AI tutor that understands the curriculum. Students can study chapters, take adaptive mock tests, track their progress, and prepare for exams — all powered by GPT-4 and LangChain.

**Built entirely solo** — architecture, backend, frontend, AI pipelines, DevOps, and deployment.

---

## 📊 Production Metrics

| Metric | Value |
|--------|-------|
| Daily Active Users | **1,000+** |
| Platform Uptime | **99.5%** |
| p95 API Latency | **< 800ms** |
| Async Task Engine | **Celery + Redis** |
| Auth System | **JWT + RBAC (3 roles)** |
| Deployment | **Docker + Nginx + CI/CD** |

---

## ✨ Core Features

### 🤖 AI Tutor Chat
- Powered by **LangChain + OpenAI GPT-4**
- Curriculum-aware: AI responses are grounded in actual chapter content (RAG pipeline)
- Reduces teacher workload while boosting student engagement
- Maintains conversation history per student session

### 📚 Chapter-Based Learning
- Structured curriculum with chapter modules
- Teachers can upload and manage content
- Students track completion per chapter

### 📝 Adaptive Mock Tests & Exam Prep
- Auto-generated tests from curriculum content
- Automated scoring engine
- Progress tracking and analytics dashboards per student

### 💳 Subscription & Billing System
- Tiered pricing with role-based access control (RBAC)
- Payment gateway integration
- Premium content gating via JWT-secured DRF endpoints

### 📊 Analytics Dashboards
- Student progress visualization
- Teacher content performance metrics
- Admin platform-wide analytics

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                             │
│              React.js + Vite + Tailwind CSS                 │
│         Redux State · JWT Auth · Role-Based UI              │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTPS / REST API
┌─────────────────────▼───────────────────────────────────────┐
│                      BACKEND (Django)                       │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  Django REST │  │    Celery    │  │  LangChain + GPT │  │
│  │  Framework   │  │   Workers    │  │  AI Tutor Engine │  │
│  │  (30+ APIs)  │  │ (Async Tasks)│  │  (RAG Pipeline)  │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                 │                   │            │
│  ┌──────▼───────┐  ┌──────▼───────┐          │            │
│  │  PostgreSQL  │  │    Redis     │◄──────────┘            │
│  │  (Multi-role │  │  (Cache +    │                        │
│  │   Schema)    │  │   Queue)     │                        │
│  └──────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│               DEPLOYMENT (Docker + Nginx)                   │
│       Docker Compose · Nginx Reverse Proxy · CI/CD          │
└─────────────────────────────────────────────────────────────┘
```

---

## 🗄️ Database Design

Multi-tenant schema supporting 3 user roles with isolated data access:

```
Users (student | teacher | admin)
  │
  ├── Courses → Chapters → Content
  │
  ├── AIConversations → Messages (per student, per chapter)
  │
  ├── MockTests → Questions → StudentAttempts → Scores
  │
  ├── Subscriptions → Plans → PaymentHistory
  │
  └── Analytics → StudentProgress · TeacherMetrics · AdminDashboard
```

---

## 🤖 AI Architecture — LangChain RAG Pipeline

```python
# Simplified flow of the AI Tutor engine
curriculum_docs → text_splitter → embeddings → vector_store (FAISS)
                                                       │
user_question ──────────────────────────────────► retriever
                                                       │
                                              relevant_chunks
                                                       │
                                              ┌────────▼────────┐
                                              │  GPT-4 + Prompt │
                                              │  Engineering    │
                                              └────────┬────────┘
                                                       │
                                           curriculum-aware response
```

---

## 🔐 Security Implementation

- **JWT Authentication** — access + refresh token rotation
- **RBAC** — 3 roles (student, teacher, admin) with permission decorators on every endpoint
- **Rate Limiting** — DRF throttling on AI endpoints
- **Input Validation** — DRF serializers with custom validators
- **HTTPS** — enforced via Nginx in production

---

## ⚡ Performance Optimizations

| Problem | Solution | Result |
|---------|----------|--------|
| Slow DB queries | PostgreSQL composite indexing | Page load 3.2s → 1.1s |
| Blocking AI calls | Celery async task queue | API stays responsive |
| Repeated queries | Redis caching layer | 35% latency reduction |
| Deployment downtime | Docker Compose + zero-downtime deploy | 4hr → 15min deploys |

---

## 🚀 Local Development Setup

```bash
# 1. Clone the repo
git clone https://github.com/Mukhtyarkhan/myustaadai.git
cd myustaadai

# 2. Set environment variables
cp .env.example .env
# Fill in: SECRET_KEY, DATABASE_URL, OPENAI_API_KEY, REDIS_URL

# 3. Start with Docker Compose
docker-compose up --build

# 4. Run migrations
docker-compose exec web python manage.py migrate

# 5. Create superuser
docker-compose exec web python manage.py createsuperuser

# 6. Visit
# Backend API: http://localhost:8000/api/
# Frontend:    http://localhost:5173/
# Admin panel: http://localhost:8000/admin/
```

---

## 🛠️ Tech Stack — Full Breakdown

| Layer | Technology |
|-------|------------|
| Frontend | React.js, Vite, Redux, Tailwind CSS, Axios |
| Backend | Python 3.11, Django 4.x, Django REST Framework |
| AI/LLM | LangChain, OpenAI GPT-4, FAISS, Prompt Engineering |
| Task Queue | Celery, Redis |
| Database | PostgreSQL (primary), Redis (cache/queue) |
| Auth | JWT (SimpleJWT), RBAC |
| DevOps | Docker, Docker Compose, Nginx, GitHub Actions |
| Testing | Pytest, Jest |
| Payments | [Payment Gateway] |

---

## 📁 Project Structure

```
myustaadai/
├── backend/
│   ├── apps/
│   │   ├── users/          # Auth, roles, JWT
│   │   ├── courses/        # Chapters, curriculum
│   │   ├── ai_tutor/       # LangChain RAG engine
│   │   ├── tests_engine/   # Mock tests, scoring
│   │   ├── subscriptions/  # Billing, plans, RBAC
│   │   └── analytics/      # Dashboards, tracking
│   ├── config/             # Settings, URLs, WSGI
│   ├── celery_app.py
│   └── manage.py
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/          # Redux slices
│   │   ├── hooks/
│   │   └── api/            # Axios service layer
│   └── vite.config.js
├── docker-compose.yml
├── nginx/
└── .github/workflows/      # CI/CD
```

---

## 🔗 Links

| Resource | Link |
|----------|------|
| 🌐 Live Platform | [myustaadai.com](https://myustaadai.com) |
| 👤 Developer | [Mukhtyar Khan](https://linkedin.com/in/mukhtyar-khan) |
| 📧 Contact | [MukhtarKhani382@gmail.com](mailto:MukhtarKhani382@gmail.com) |
| 💼 Portfolio | [mukhtyar-portfolio.vercel.app](https://mukhtyar-portfolio.vercel.app) |

---

*Built with ❤️ in Pakistan · Deployed for the world · Aligned with Saudi Vision 2030 🇸🇦*
