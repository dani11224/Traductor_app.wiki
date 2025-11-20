# 09 – Requirements Checklist

This page ensures that **no requirement from the project brief is missed**.

## 1. Workflow Requirements

| Area              | Requirement (Brief)                                  | Where it is documented                 | Status |
|-------------------|------------------------------------------------------|----------------------------------------|--------|
| Definition         | Success criteria, user stories, requirements, etc.  | [01 – Definition](01-Definition.md)     | [ ]    |
| Design (Figma)     | Architecture and UI in Figma                        | [03 – UX / UI Design](03-UX-UI-Design.md) | [ ]    |
| Development        | App implemented according to design                 | [06 – Implementation Details](06-Implementation-Details.md) | [ ]    |
| Real User Testing  | Tests with real users and adjustments               | [07 – Testing & User Feedback](07-Testing-and-User-Feedback.md) | [ ]    |
| Presentation       | Pitch + demo + business model                       | [08 – Business Model & Pitch](08-Business-Model-and-Pitch.md) | [ ]    |

## 2. Technical Requirements Mapping

| Requirement                              | Implementation Summary                                      | Details Page                                        | Status |
|------------------------------------------|-------------------------------------------------------------|-----------------------------------------------------|--------|
| Frontend: React Native/Kotlin            | React Native + Expo                                         | [04 – Architecture](04-Architecture-and-Technical-Requirements.md) | [ ] |
| User Authentication                      | Supabase Auth (email/password)                              | 04, 06                                              | [ ] |
| Visual Consistency (Figma)               | Theme + components aligned to Figma                         | [03 – UX / UI Design](03-UX-UI-Design.md)          | [ ] |
| Intuitive Navigation (tabs/drawer)       | Bottom tab navigation                                       | 03, 04                                              | [ ] |
| Chatbot / Virtual Assistant              | AI assistant integrated via external AI API                 | 04, 06                                              | [ ] |
| Code Scanning (QR / photo)               | Scanner screen (barcode or image capture)                   | 04, 06                                              | [ ] |
| Local Data Management (offline)          | AsyncStorage / local cache                                  | 04, 06                                              | [ ] |
| External Library Integration             | PDF viewer / scanner / other key library                    | 04                                                  | [ ] |
| External API Usage                       | Translation API + AI assistant API                          | 04                                                  | [ ] |
| Notifications                            | Expo Notifications (local/push)                             | 04, 06                                              | [ ] |

> The **Status** column (e.g., `[ ]`, `[x]`) can be updated as the implementation progresses.
