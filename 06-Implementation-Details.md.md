# 06 – Implementation Details

This section explains how a typical user interacts with the MVP and how each screen behaves.

## 1. Main User Flow

1. **Onboarding / Login**
   - User opens the app and sees the brand + short explanation.
   - If not logged in, the user chooses **Register** or **Login**.
   - Authentication uses Supabase (email/password).

2. **Library Screen**
   - After logging in, the user lands on their **Library**.
   - Documents are listed with title, optional cover, and language tags.
   - A button allows the user to **upload a new document**.

3. **Upload Document**
   - User selects a PDF from their device.
   - The app uploads it to Supabase storage and creates a DB record.
   - Library updates with the new document.

4. **Document Viewer & Translation**
   - User taps a document card to open the viewer.
   - Viewer shows the original content.
   - Controls allow:
     - Switching between original and translated view.
     - Triggering translation via the backend (`/pdf-translate`).
   - While translation is in progress, user sees a loading state.
   - Once done, translated file is retrieved and displayed.

5. **AI Assistant**
   - From the viewer, user can open the assistant.
   - User can ask:
     - “Explain this paragraph”
     - “Define this word”
     - “Give me a simpler explanation of this concept”
   - Assistant returns text answers based on the document context.

6. **Scanner (QR / Photo)**
   - User opens the scanner tab/screen.
   - Uses camera to scan a QR or capture a photo of text.
   - Extracted text is sent to the translation service or assistant.

7. **Offline & Notifications**
   - Recently opened documents are cached for offline access.
   - Notifications inform the user when long-running translation tasks are done (if implemented).

## 2. Screen-by-Screen Details

> TODO: Add specific props/state details per screen based on the final implementation.

- **Auth Screens**
  - Validation, error messages, navigation after login.
- **Library**
  - Pagination (if needed), pull-to-refresh, empty state screens.
- **Viewer**
  - Page controls, zoom (if supported), error states if the translation fails.
- **Assistant**
  - Message list, input field, “typing…” indicators.
- **Scanner**
  - Permissions handling, feedback if scan fails.
- **Profile/Settings**
  - Editing profile fields, saving preferences to Supabase.

## 3. Error Handling

Common error cases:

- Upload failure:
  - Show alert, retry option.
- Translation failure:
  - Show fallback message, keep original document accessible.
- Network issues:
  - Inform user, rely on cached content when possible.

> Detailed technical issues and fixes are tracked in a separate `Troubleshooting` section or within this page as needed.
