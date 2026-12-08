# Questiva — Offline JAMB UTME CBT App

Offline JAMB UTME CBT practice project covering past questions from **1998 to 2026**, featuring:
- Subject combination selection (Use of English + 3 electives) and live countdown timer
- Offline activation flow (₦3,000 via PalmPay to account `8123800747` with WhatsApp receipt confirmation)
- PIN-protected vault (`0747`) for managing and exporting activation codes
- Automated Android APK builds via **GitHub Actions** (`.github/workflows/build-apk.yml`)

## Uploading to GitHub
1. Extract this folder and initialize a Git repository inside it (`git init`).
2. Stage and commit the files (`git add . && git commit -m "Initial Questiva repository"`).
3. Push to your GitHub repository (`git remote add origin <YOUR_REPO_URL> && git push -u origin main`).
4. Open the **Actions** tab on GitHub and run **Build Questiva Android APK**.
