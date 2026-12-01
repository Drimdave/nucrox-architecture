# Nucrox (formerly NextJobQuest): architecture overview

**Role:** Founding engineer and only engineer, October 2024 to March 2026
**Code:** private repository (proprietary)

## Summary

Nucrox is a paid AI job search product with a Next.js web app, a Chrome extension that fills job applications and a voice interview coach. This repository describes how the parts fit together.

## 1. Core stack

* **Framework:** Next.js 14 (App Router), React 18, TypeScript 5
* **Sign in:** NextAuth with Google OAuth and with email and password
* **Data:** Firebase (Firestore) for credit balances, daily counters, applications and interview sessions; Supabase storage for CV files
* **AI:** Google Gemini, Groq and Vapi (voice)
* **Billing:** Stripe
* **Content:** Sanity CMS
* **Interface:** Tailwind CSS and Radix UI

## 2. How it works

### A. Chrome extension
A Manifest V3 extension runs content scripts on LinkedIn job pages. It sends a token with its requests to the Next.js backend and fills application forms inside the user's own browser session.

### B. Document pipeline
The server loads the user's CV from storage, extracts the PDF text with `pdf-parse`, trims the CV and the job description to a set length and places both in the model prompt. Cover letters stream back to the browser as they are written.

### C. Voice interview coach
The browser runs a WebRTC call through `@vapi-ai/web`. When the session ends, the transcript goes to the backend, which stores it and asks a model for feedback.

### D. Credits and billing
A signature verified Stripe webhook adds credits to the user's balance in Firestore with an atomic increment. The main AI features charge credits. For automated applications, one Firestore transaction rechecks the daily limit and deducts the credits, so parallel extension requests cannot pass the limit together.

### E. Documents in the browser
CV and cover letter PDFs are produced on the client with `@react-pdf/renderer`, `html2canvas` and `pdf-lib`.

## 3. Screenshots

### Dashboard and credits
![Nucrox dashboard](./assets/dashboard.png)

### Chrome Web Store listing
![Chrome Web Store listing](./assets/chrome-store.png)

### Extension on LinkedIn
![Extension filling a LinkedIn application](./assets/linkedin-dom.png)

### Application tracking
![Application tracker](./assets/job-success.png)

---
The source code is private. I am happy to talk through the design in an interview.
