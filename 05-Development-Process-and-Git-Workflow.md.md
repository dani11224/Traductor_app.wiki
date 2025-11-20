# 05 – Development Process & Git Workflow

## 1. Branching Strategy

Main branches:

- `main` – Stable code, used for demos and final submission.
- `dev` – Integration branch for features (optional, depending on repo setup).

Feature branches:

- `feature/translation-logic`
- `feature/pdf-viewer`
- `feature/ai-assistant`
- `feature/qr-or-photo-scanner`
- `feature/notifications`
- etc.

Typical flow:

1. Update local main:
   ```bash
   git checkout main
   git pull
