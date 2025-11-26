# Lektia – Mobile Translation Reader


## 1. Overview

Lektia is a mobile application (MVP) built with **React Native + Expo** that allows users to:

- Upload and organize documents (PDFs / books).
- Read them comfortably on mobile.
- Translate the content into other languages while **preserving layout and images** through a backend translation pipeline.
- Interact with an **AI assistant** to clarify vocabulary, ask questions about the text, and get contextual help.

The app is designed as a digital solution for a specific business (to be defined here, e.g., a language academy, a digital publisher, or an edtech startup) and aims to provide **tangible value** by improving how users consume and translate reading materials.

## 2. Project Scope (MVP)

The MVP focuses on:

- Document library and viewer.
- Basic translation flow of full documents or selected sections.
- User authentication and profile management.
- Integration with:
  - Backend translation service (FastAPI + external translation API).
  - Supabase (auth + storage + database).
  - AI assistant for reading support.
  - Offline data and notifications.

## 3. Documentation Map (Wiki)

- [01 – Definition](01-Definition.md)
- [02 – Business & Value Proposition](02-Business-and-Value-Proposition.md)
- [03 – UX / UI Design](03-UX-UI-Design.md)
- [04 – Architecture & Technical Requirements](04-Architecture-and-Technical-Requirements.md)
- [05 – Development Process & Git Workflow](05-Development-Process-and-Git-Workflow.md)
- [06 – Implementation Details](06-Implementation-Details.md)
- [07 – Testing & User Feedback](07-Testing-and-User-Feedback.md)
- [08 – Business Model & Pitch](08-Business-Model-and-Pitch.md)
- [09 – Requirements Checklist](09-Requirements-Checklist.md)

## 4. How to Run the App (Short Version)

> Detailed setup in: [04 – Architecture & Technical Requirements](04-Architecture-and-Technical-Requirements.md)

1. Clone the main repository.
2. Configure environment variables (`.env` files) for:
   - Supabase URL and API key.
   - Translation backend URL.
   - AI assistant API key.
3. Install dependencies and run:
   - Frontend (Expo): `npm install` → `npx expo start`.
   - Backend (FastAPI): `pip install -r requirements.txt` → `uvicorn pdf_tools.server:app --reload`.
4. Create an account in the app and start testing the main flows:
   - Upload document → View → Translate → Interact with assistant.