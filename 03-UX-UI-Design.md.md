# 03 – UX / UI Design

## 1. Figma Prototype

> TODO: https://www.figma.com/make/C9CaY6aU3yilJbqmIKJMyS/Login-Screen?node-id=0-1&t=zw70Wey3RQiXktOL-1

The UX/UI design for ProjectName was first created in **Figma**, following these principles:

- Mobile-first layout.
- Dark theme with accent colors (neon / pastel) for a modern reading experience.
- Clear hierarchy between navigation, content, and actions.

## 2. Navigation Structure

The app uses **tab navigation (bottom tabs)** plus stacked screens where needed. Example:

- **Library tab** – List of documents, upload button.
- **Search tab** – Search within documents or the library.
- **Translate/Assistant tab** – Shortcut to AI assistant and translation tools.
- **Profile tab** – User info, settings, preferences.
- (Optional) Additional tab for experimental features (e.g., scanner, maps).

Navigation must be:

- **Intuitive** – based on common mobile patterns.
- **Consistent** – Same icons, colors, and typography across screens.
- **Accessible** – Clear contrasts and font sizes.

## 3. Key Screens

- **Onboarding / Login / Register**
  - Show brand, basic explanation, and login/register forms.
- **Library Screen**
  - Card/grid/list view of uploaded documents.
  - Floating action button or top action for **upload**.
- **Document Viewer**
  - Full-screen reading view.
  - Controls for:
    - Switching between original and translated version.
    - Adjusting font size (if applicable).
    - Opening AI assistant.
- **AI Assistant Screen or Overlay**
  - Chat-style interface.
  - Quick actions (e.g., “Explain this paragraph”, “Define this word”).
- **Scanner Screen (QR / Photo)**
  - Camera preview.
  - Controls to capture and process the image for translation.
- **Profile & Settings**
  - Profile info (name, email).
  - Language preferences.
  - Notifications settings.

## 4. Visual Design

- **Color Palette**
  - Background: dark (e.g., `#0E1218`).
  - Surface / cards: slightly lighter dark (e.g., `#121723`, `#161B2A`).
  - Primary: soft purple/violet (e.g., `#A5B4FC`).
  - Accent: teal/green for highlights (e.g., `#7ADCC4`).

- **Typography**
  - Sans-serif fonts for readability.
  - Larger font sizes for titles, comfortable sizes for body text.

- **Components**
  - Buttons with rounded corners and clear states (default/pressed/disabled).
  - Cards for documents, with cover image (if available) and title/author.
  - Chips or tags for languages, file types, etc.

## 5. Consistency Rules

- All screens must follow the Figma layout as closely as possible.
- Colors and component styles should be centralized in a theme file (e.g., `theme.ts`).
- Iconography should be coherent (e.g., using Ionicons consistently).
