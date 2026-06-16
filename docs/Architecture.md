# Zerpinator AI — System Architecture

## Overview

Zerpinator AI is designed as an AI-native cognitive learning platform combining:

* Knowledge Management
* Deep Research
* Retrieval-Augmented Generation (RAG)
* Flashcard Generation
* Spaced Repetition
* Gamification
* Intelligent Scheduling

The architecture prioritizes:

* Scalability
* Fast AI response times
* Modular development
* Future microservice expansion
* Strong user experience

---

# Core Stack

## Frontend

Framework:

* Next.js 15+ (App Router)

Styling:

* Tailwind CSS

Animations:

* Framer Motion

UI Components:

* HeroUI

Generated Components:

* v0.dev
* 21st.dev

---

## Backend

Authentication:

* Supabase Auth

Database:

* Supabase PostgreSQL

Vector Database:

* pgvector

Storage:

* Supabase Storage

Realtime:

* Supabase Realtime

Edge Logic:

* Supabase Edge Functions

---

## AI Layer

Provider:

* Open Cloud

Future Providers:

* OpenAI
* Anthropic
* Google Gemini

Capabilities:

* RAG
* Deep Research
* Summarization
* Flashcard Generation
* Scheduling
* Planning
* Classification

---

## Billing

Provider:

* Stripe

Capabilities:

* Monthly subscriptions
* Annual subscriptions
* Usage tracking
* Feature gating

---

## Deployment

Frontend:

* Vercel

Backend:

* Supabase Cloud

Monitoring:

* PostHog
* Sentry

---

# High-Level Flow

User

↓

Next.js Frontend

↓

Supabase Auth

↓

Application Services

↓

AI Layer + Database

↓

Response Stream

↓

Frontend Rendering

---

# Design Principles

* Modular architecture
* AI-first workflows
* Fast interactions
* Offline-tolerant structure
* Future-proof scalability
* Component reusability
* Premium user experience
