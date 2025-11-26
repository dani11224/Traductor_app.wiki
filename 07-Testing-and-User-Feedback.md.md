# 07 – Testing & User Feedback

This page describes how **ProjectName** was (and will be) tested, both technically and with **real users**, as required by the course brief. It connects the app’s main flows (auth, library, viewer, translation, assistant, scanner, offline) with concrete test scenarios and feedback.

> Replace any placeholder values (dates, number of participants, devices) with your real data once tests are executed.

---

## 1. Testing Strategy

Testing for ProjectName is divided into three main layers:

1. **Functional / Scenario-based testing**
   - End-to-end manual tests following real user flows:
     - Sign up → login → upload PDF → open in viewer → translate → use assistant.
   - Focus on verifying that each **user story** in [01 – Definition](01-Definition.md) works as expected.

2. **Integration testing**
   - Verifying the communication between:
     - Mobile app ↔ Supabase (auth, database, storage).
     - Mobile app ↔ FastAPI `/pdf-translate` backend.
     - Backend ↔ external translation API and AI API.
   - Ensuring that failures in one layer are handled gracefully in the UI.

3. **Usability / Real user testing**
   - Testing with actual users to see:
     - If navigation is intuitive.
     - If translation + assistant truly improve the reading experience.
   - Measuring perceived difficulty and collecting suggestions for improvement.

---

## 2. Test Environments & Devices

To reflect realistic conditions, tests are run on:

- **Android Emulator**
  - Example: Pixel 6 / Android 14 in Android Studio.
- **Physical Devices**
  - Android phone(s) (e.g., Samsung S24 FE and other mid-range devices).
- **Backend & Services**
  - Supabase project (auth + Postgres + storage).
  - FastAPI server running locally or in a dev environment.
  - External translation API (configured via `LT_URL`, `LT_API_KEY`, etc.).
  - AI API for the assistant (dev key, test quota).

Network conditions:

- **Wi-Fi** with stable connection.
- **Limited connectivity** (simulated by disabling Wi-Fi or enabling airplane mode) to test offline behavior.

---

## 3. Functional Test Scenarios

The following scenarios map directly to key user flows described in
[06 – Implementation Details](06-Implementation-Details.md).

### 3.1. Authentication & Profile

**Scenario A1 – Register new user**

- **Preconditions**
  - User does not have an existing account with that email.
- **Steps**
  1. Open app.
  2. Tap “Sign up”.
  3. Enter valid name, email, and password.
  4. Submit form.
- **Expected Result**
  - Account is created in Supabase.
  - App shows success or logs user in automatically.
  - User sees the Library screen.

**Scenario A2 – Login existing user**

- **Preconditions**
  - Account already exists in Supabase.
- **Steps**
  1. Open app.
  2. Tap “Login”.
  3. Enter valid email and password.
  4. Submit.
- **Expected Result**
  - User is authenticated.
  - Session is stored securely.
  - Navigation redirects to Library.

**Scenario A3 – Invalid credentials**

- **Steps**
  1. Attempt to log in with wrong password or random email.
- **Expected Result**
  - User stays on login screen.
  - Clear error message is displayed (no crash).
  - No partial/invalid session is created.

---

### 3.2. Library & Document Upload

**Scenario L1 – Upload valid PDF**

- **Preconditions**
  - User is logged in.
- **Steps**
  1. From Library, tap “Upload document”.
  2. Choose a valid PDF file from device.
  3. Confirm upload.
- **Expected Result**
  - File is uploaded to Supabase storage.
  - A record is created in the `documents` table.
  - Library list refreshes and shows the new document.

**Scenario L2 – Empty library**

- **Preconditions**
  - New user with no documents.
- **Steps**
  1. Log in as new user.
  2. Open Library.
- **Expected Result**
  - Library shows friendly empty state message (e.g., “No documents yet”).
  - Button or hint invites user to upload their first document.

---

### 3.3. Document Viewer & Translation

**Scenario V1 – Open document**

- **Preconditions**
  - User has at least one uploaded document.
- **Steps**
  1. Tap a document card in Library.
- **Expected Result**
  - App opens the viewer.
  - PDF is rendered correctly.
  - Toolbar or actions (translate, assistant, etc.) are visible.

**Scenario T1 – Translate full document**

- **Preconditions**
  - User is logged in and has a document that can be translated.
  - Backend `/pdf-translate` is running and correctly configured.
- **Steps**
  1. Open document in viewer.
  2. Tap “Translate” (or equivalent button).
  3. Choose source and target language (if required).
  4. Confirm and wait.
- **Expected Result**
  - UI shows loading/processing state.
  - App calls backend endpoint.
  - When translation is complete:
    - Translated document is stored/accessed.
    - Viewer updates to show translated version.
    - Layout and images are preserved as much as possible.

**Scenario T2 – Translation failure (backend down)**

- **Preconditions**
  - Simulate backend down or invalid API key.
- **Steps**
  1. Attempt to translate a document.
- **Expected Result**
  - App shows clear error message (e.g., “Translation service unavailable”).
  - App does **not crash**.
  - Original document remains accessible.

---

### 3.4. AI Assistant

**Scenario C1 – Ask assistant about a paragraph**

- **Preconditions**
  - AI endpoint configured.
  - User has an open document.
- **Steps**
  1. Open viewer.
  2. Select a paragraph or tap “Ask assistant”.
  3. Type: “Explain this paragraph in simpler terms.”
  4. Send message.
- **Expected Result**
  - App sends request to AI API.
  - Assistant’s reply appears in chat UI.
  - User can scroll through conversation and send more questions.

**Scenario C2 – Assistant offline**

- **Preconditions**
  - Simulate AI API failure or invalid key.
- **Steps**
  1. Open assistant and send a question.
- **Expected Result**
  - App shows error message and suggests trying again later.
  - No infinite loading or crash.

---

### 3.5. Scanner (QR / Photo) – If implemented in MVP

**Scenario S1 – Scan QR or capture photo**

- **Preconditions**
  - Camera permissions granted.
- **Steps**
  1. Open Scanner tab.
  2. Scan a QR code **or** capture a photo of text.
- **Expected Result**
  - App reads content.
  - Extracted text is shown and can be sent to translation or assistant.

**Scenario S2 – Permissions denied**

- **Steps**
  1. Deny camera permission.
  2. Open Scanner tab.
- **Expected Result**
  - App shows message explaining why camera access is needed.
  - Provides shortcut to settings or permission request.

---

### 3.6. Offline & Notifications

**Scenario O1 – Offline reading**

- **Preconditions**
  - User has opened at least one document while online.
- **Steps**
  1. Open document online.
  2. Close app.
  3. Switch device to offline (airplane mode).
  4. Reopen app and go to Library.
- **Expected Result**
  - Library is visible (from cached data).
  - Recently opened document is accessible for reading (limited functionality if needed).
  - Translation may be disabled or show message requiring connection.

**Scenario N1 – Translation completion notification**

- **Preconditions**
  - Notifications configured in Expo.
  - Translation process takes a noticeable time.
- **Steps**
  1. Trigger translation.
  2. Navigate away from viewer or lock device.
- **Expected Result**
  - When translation is done, user receives a local/push notification indicating that the document is ready.

---

## 4. Test Case Summary Table (Example)

> This table can be expanded with more detailed fields (priority, tester, date, result).

| ID   | Scenario                            | Area        | Result (Pass/Fail) | Notes                      |
|------|-------------------------------------|-------------|--------------------|----------------------------|
| A1   | Register new user                   | Auth        |                    |                            |
| A2   | Login existing user                 | Auth        |                    |                            |
| L1   | Upload valid PDF                    | Library     |                    |                            |
| V1   | Open document in viewer             | Viewer      |                    |                            |
| T1   | Translate full document             | Translation |                    |                            |
| T2   | Translation failure handling        | Translation |                    |                            |
| C1   | Ask assistant about a paragraph     | Assistant   |                    |                            |
| C2   | Assistant offline handling          | Assistant   |                    |                            |
| S1   | Scan QR / capture photo             | Scanner     |                    |                            |
| O1   | Offline reading of recent document  | Offline     |                    |                            |
| N1   | Notification when translation ends  | Notifications|                   |                            |

---

## 5. Real User Testing

### 5.1. Objectives

Real user testing aims to validate:

- If users can complete key tasks **without explanation**, such as:
  - Registering / logging in.
  - Uploading and opening a document.
  - Translating content.
  - Using the AI assistant.
- How users **perceive the UX** (clarity, aesthetics, ease of use).
- Whether the app genuinely helps with **reading and understanding** foreign texts.

### 5.2. Participants

> Adjust once testing is done.

- **Number of participants:** e.g., 5–10.
- **Profile:** University students / potential target users who often read PDFs for study.
- **Context:** Tests performed individually, with observer taking notes.

### 5.3. Tasks for Test Users

Each participant is asked to:

1. **Task T1 – First-time user**
   - Install or open the app.
   - Create an account and log in.
2. **Task T2 – Upload & open**
   - Upload a PDF (provided by the test or their own).
   - Locate it in the library and open it.
3. **Task T3 – Translate**
   - Trigger translation of the document or a selected page.
   - Switch between original and translated views.
4. **Task T4 – Ask the assistant**
   - Open the assistant.
   - Ask at least one question about a paragraph (e.g., “Explain this in simple English”).
5. **Task T5 – Scanner (if available)**
   - Use the scanner to capture text and translate it.

After each session, users complete a **short questionnaire** (e.g., 1–5 rating):

- How easy was it to navigate the app?
- How clear was the translation feature?
- Did the AI assistant’s answers help you?
- Would you use this app again for reading foreign documents?

---

## 6. Feedback & Insights (Example Template)

> Replace with real observations once tests are complete.

### 6.1. Positive Findings

- Users liked the **dark theme** and modern look.
- Most participants found the **Library → Viewer flow** straightforward.
- The idea of **asking the assistant directly from the reader** was perceived as “very helpful” for complex texts.

### 6.2. Pain Points

- Some users did not immediately see how to **start translation** (button placement or label not obvious).
- Error messages when translation failed were not descriptive enough.
- Scanner screen could be confusing if permissions are denied (no clear guidance).

### 6.3. Quantitative Summary (Example)

- **Ease of navigation:** average rating 4.2 / 5.
- **Perceived usefulness of translation:** 4.5 / 5.
- **Perceived usefulness of AI assistant:** 4.0 / 5.
- **Visual design satisfaction:** 4.6 / 5.

---

## 7. Changes Based on User Feedback

> This section documents what was actually changed after testing.

Example changes:

1. **Translation button redesign**
   - Moved to a more visible location in the viewer toolbar.
   - Label changed from “Translate PDF” to “Translate document” and added icon.

2. **Improved error handling**
   - Added specific messages for:
     - Backend unreachable.
     - File too large.
     - Translation quota exceeded.
   - Ensured the original document remains readable in all cases.

3. **Scanner guidance**
   - Added onboarding text explaining that camera permissions are needed.
   - Added a “Go to Settings” button when permission is denied.

4. **Assistant usability**
   - Added quick-action suggestions (“Summarize this page”, “Explain vocabulary”).
   - Improved layout of messages for better readability.

---

## 8. Conclusions

Testing and user feedback confirm that:

- The **core flows** (auth, library, viewer, translation) are understandable and usable.
- The **translation + assistant** combination adds real value for users who work with foreign-language documents.
- There are still opportunities to refine:
  - How advanced features (scanner, notifications) are discovered.
  - Performance for larger PDFs.
  - The clarity of certain messages and labels.

These insights guide the next iterations of ProjectName, ensuring that the app not only meets the technical requirements of the course but also aligns with real user needs.
