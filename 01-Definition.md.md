# 01 – Definition

This section documents the **core definition** of the project, including success criteria, user stories, requirements, constraints, and risks, as requested in the project brief.

---

## 1. Success Criteria

The project will be considered successful if:

1. **Functional MVP**
   - A user can register, log in, and access their personal library.
   - A user can upload at least one PDF/book and view it in the app.
   - A user can trigger a translation flow (document or section) and receive translated content.
   - The app can function partially **offline** (e.g., cached documents / last session).

2. **Technical Requirements Met**
   - Frontend built with **React Native + Expo**.
   - Backend integration (FastAPI and/or Supabase).
   - Secure user authentication.
   - Navigation with tabs/drawer.
   - AI-based chatbot/assistant.
   - QR or photo-based scanning.
   - Local data management (offline).
   - Use of at least one external library and one external API.
   - Notifications (local and/or push).

3. **Usability & UX**
   - Users can understand the navigation without training.
   - Design is visually consistent with the Figma prototype.
   - Positive feedback from real user testing (e.g., at least 70% of test users consider it “easy” or “very easy” to use).

4. **Business & Presentation**
   - Clear value proposition for the selected business.
   - Coherent business model and pitch deck.
   - Working live demo during the final presentation.

---

## 2. User Stories

> Note: Adjust the actor names and language if needed.

### 2.1. Authentication & Profile

- **US-01** – As a *user*, I want to **create an account** so that I can save my documents and settings.
- **US-02** – As a *user*, I want to **log in securely** so that only I can access my library.
- **US-03** – As a *user*, I want to **see my profile and basic information** (name, email) so I feel identified within the app.

### 2.2. Library & Documents

- **US-04** – As a *user*, I want to **upload PDF files** so that I can read them in the app.
- **US-05** – As a *user*, I want to **see a list of my documents** so that I can quickly open any of them.
- **US-06** – As a *user*, I want to **open a document in a reader view** so I can read comfortably on mobile.

### 2.3. Translation

- **US-07** – As a *user*, I want to **translate a whole document** into another language so I can read content that is not in my native language.
- **US-08** – As a *user*, I want to **translate a selected paragraph or page** so I have more control over what gets translated.
- **US-09** – As a *user*, I want translations to **preserve layout and images** so that the reading experience remains familiar.

### 2.4. AI Assistant

- **US-10** – As a *user*, I want to **ask an AI assistant about the text** (definitions, explanations) so I can improve my understanding.
- **US-11** – As a *user*, I want to **get examples of usage** for difficult vocabulary so that I can learn new words in context.

### 2.5. Scanning / Visual Input

- **US-12** – As a *user*, I want to **scan a code or capture a photo of text** so that I can quickly bring external content into the app for translation.

### 2.6. Offline & Notifications

- **US-13** – As a *user*, I want to **access recently opened documents offline** so I can keep reading without internet.
- **US-14** – As a *user*, I want to **receive notifications** (e.g., when a translation is ready or when new features are available) so that I stay informed.

---

## 3. Requirements

### 3.1. Functional Requirements

- **FR-01** – The system shall allow user registration and login.
- **FR-02** – The system shall allow users to upload PDF files.
- **FR-03** – The system shall store documents in a backend (e.g., Supabase storage).
- **FR-04** – The system shall provide a document viewer inside the app.
- **FR-05** – The system shall integrate with a translation backend to process PDFs.
- **FR-06** – The system shall display translated content preserving layout and images as much as possible.
- **FR-07** – The system shall integrate a chatbot / virtual assistant for user support.
- **FR-08** – The system shall include QR scanning or photo capture for visual information.
- **FR-09** – The system shall manage local data for offline access.
- **FR-10** – The system shall show local and/or push notifications related to document and translation events.

### 3.2. Non-Functional Requirements

- **NFR-01 (Usability)** – The app shall follow the UX/UI design defined in Figma.
- **NFR-02 (Performance)** – Document loading and basic navigation should respond in less than X seconds under normal network conditions.
- **NFR-03 (Security)** – Authentication tokens and user data shall be handled securely (HTTPS, secure storage).
- **NFR-04 (Maintainability)** – Codebase shall follow consistent structure and naming conventions.
- **NFR-05 (Availability)** – Core features should work even when the backend is temporarily unavailable (e.g., offline reading).

---

## 4. Constraints

- **C-01 – Time constraint:** The MVP must be completed within the course timeline (third term).  
- **C-02 – Technology constraint:** Frontend must be implemented using **React Native with Expo** or **Kotlin/Swift** (this project uses React Native + Expo).  
- **C-03 – Backend constraint:** Must choose a backend technology such as Firebase, Supabase, or custom backend (this project uses Supabase + FastAPI translation service).  
- **C-04 – Business scope:** Only one business scenario is considered; the MVP must focus on that single business.  
- **C-05 – Device constraint:** Designed primarily for mobile devices (Android target, with iOS support when possible).

---

## 5. Risks and Mitigation Strategies

- **R-01 – Translation quality is poor.**  
  - *Impact:* Users may not trust the app.  
  - *Mitigation:* Allow switching back to original text; use a reliable external translation API; provide a way to highlight uncertain translations.

- **R-02 – PDF layout breaks after translation.**  
  - *Impact:* Reading experience becomes confusing.  
  - *Mitigation:* Keep a “simple text mode” as fallback; limit which elements are transformed; test with real PDFs early.

- **R-03 – Performance issues with large files.**  
  - *Impact:* Slow loading, possible crashes.  
  - *Mitigation:* Limit maximum file size for MVP; show progress indicators; pre-process files server-side.

- **R-04 – AI assistant latency or downtime.**  
  - *Impact:* Poor user experience when asking questions.  
  - *Mitigation:* Cache recent answers; show “assistant offline” state; degrade gracefully.

- **R-05 – Tight deadlines / scope creep.**  
  - *Impact:* Incomplete MVP.  
  - *Mitigation:* Prioritize must-have features (upload, view, basic translation, auth) before adding advanced options (assistant, notifications, etc.).

- **R-06 – Backend configuration issues (Supabase, keys, policies).**  
  - *Impact:* Upload/translation errors; broken features.  
  - *Mitigation:* Document environment setup; add troubleshooting section; test early on actual devices.
