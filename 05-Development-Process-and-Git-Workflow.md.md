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
2. Create a feature branch:
   ```bash
   git checkout -b feature/translation-logic
3. Implement changes, then:
   ```bash
   git add .
   git commit -m "Implement initial PDF translation flow"
   git push -u origin feature/translation-logic
4. Open pull request (PR) from feature/translation-logic to main or dev.
5. Review, test, and merge.

## 2. Commit Practices

- Use clear, descriptive messages:
* feat: add document upload screen
