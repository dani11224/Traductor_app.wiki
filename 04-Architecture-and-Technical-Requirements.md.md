# 04 – Architecture & Technical Requirements

This section describes the technical architecture and explicitly maps the project to the **technical requirements** defined in the brief.

---

## 1. High-Level Architecture

**Frontend (Mobile):**

- React Native + Expo.
- Navigation: Expo Router / React Navigation with tab-based layout.
- Screens: login, library, viewer, assistant, scanner, profile, settings.

**Backend:**

- **Translation service:** FastAPI (`pdf_tools/server.py`).
  - Endpoint: `/pdf-translate`.
  - Responsibilities:
    - Download PDF from a signed URL.
    - Extract layout.
    - Call external translation API.
    - Rebuild translated PDF with images.
    - Return translated file to the app.

- **Backend services via Supabase:**
  - Authentication (email/password).
  - Database (PostgreSQL) for users, documents, translation records.
  - Storage buckets for uploaded documents and translated outputs.

**External Services:**

- Translation API (via `LT_URL` / `LT_API_KEY` or similar).
- AI assistant API (e.g., OpenAI / Gemini / other).
- Notification services (Expo Notifications / FCM).

---

## 2. Technical Requirements Mapping

### 2.1. Frontend Technology

- Requirement: *“The app must be developed in React Native or Kotlin…”*  
- Implementation: The project uses **React Native with Expo** as the main frontend framework.

### 2.2. User Authentication

- Requirement: *“Implement a secure user registration and validation system (e.g., Firebase authentication).”*  
- Implementation:
  - Chosen provider: **Supabase Auth**.
  - Email/password authentication.
  - Session persisted securely on device.
  - User profiles table for additional data if needed.

### 2.3. Visual Consistency with Figma

- Requirement: UX/UI must match the Figma design.  
- Implementation:
  - Theme object centralizing colors, fonts, sizes.
  - Reusable components for buttons, cards, and typography.
  - Screens implemented following the Figma layout described in [03 – UX / UI Design](03-UX-UI-Design.md).

### 2.4. Intuitive Navigation

- Requirement: *“Provide clear and concise navigation, using either a drawer menu or tabs…”*  
- Implementation:
  - Bottom tab navigation for main sections (Library, Search, Assistant, Profile, etc.).
  - Stack navigation for deeper screens (e.g., document detail → viewer).
  - Navigation defined via Expo Router / React Navigation.

### 2.5. Chatbot or Virtual Assistant (AI)

- Requirement: *“Include a chatbot or virtual assistant using an AI service…”*  
- Implementation plan:
  - Screen or overlay for an AI assistant.
  - Backend endpoint that connects to an AI API.
  - Use cases:
    - Explain vocabulary.
    - Summarize sections.
    - Answer questions about the current document.

> Status: Design defined, implementation integrated gradually within MVP.

### 2.6. Code Scanning (QR / Photo)

- Requirement: *“Integrate a QR code reader or photo capture option…”*  
- Possible implementation:
  - Use `expo-barcode-scanner` for QR codes **and/or**
  - Use `expo-image-picker` for capturing photos of text.
- Flow:
  - User opens scanner screen.
  - Scans or captures an image.
  - App sends text or image to backend for extraction/translation.

### 2.7. Local Data Management (Offline)

- Requirement: *“Include functionality to manage data locally, enabling offline access.”*  
- Implementation:
  - Use `AsyncStorage` or SQLite (via `expo-sqlite`) to:
    - Cache user session.
    - Store metadata of last opened documents.
    - Cache key content for offline reading.
  - UI indicates when content is available offline.

### 2.8. External Libraries Integration

- Requirement: *“Include at least one external library that offers a key functionality.”*  
- Possible choices (examples, adjust to final code):
  - PDF viewer library for React Native.
  - Lottie for animations in onboarding / empty states.
  - Map or visualization library if needed.

> In this project, the PDF rendering / viewer library and scanner libraries count as core external libraries.

### 2.9. External APIs Usage

- Requirement: *“Integrate at least one external API that adds value.”*  
- Implementation:
  - Translation API (LanguageTool / DeepL / similar).
  - AI assistant API.

These provide:

- Automated translation of large texts.
- Intelligent support for users via the assistant.

### 2.10. Notifications

- Requirement: *“Implement local and/or push notifications…”*  
- Possible implementation:
  - Use Expo Notifications.
  - Trigger local notifications when:
    - A translation process finishes.
    - There are updates or reminders related to reading.

---

## 3. Environment Variables & Configuration

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `TRANSLATION_API_URL`
- `TRANSLATION_API_KEY`
- `AI_API_KEY` (assistant)
- Any other needed secrets.

> These values are stored in `.env` files and never committed to the repository.

---

## 4. Deployment & Platforms

- **Development environment:** Android emulator, Expo Go, and physical devices.
- **Future work:** Build signed APK for personal testing and potential deployment.
