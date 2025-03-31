# 🌐 MP-Website – Bewerbungsplattform von Marco Puric

> **Zweck:** Eine interaktive Website als digitale Bewerbung – modern, mobilfähig und erweiterbar mit KI-Funktionalitäten.

---

## 📋 Inhaltsverzeichnis

1. [🔧 Projektüberblick & Zielsetzung](#-projektüberblick--zielsetzung)
2. [🧱 Projektstruktur](#-projektstruktur)
3. [🚀 Features & Funktionen](#-features--funktionen)
4. [🧠 KI-Assistenzsystem](#-ki-assistenzsystem)
5. [🛠️ Dev Setup & Tasks](#️-dev-setup--tasks)
6. [📦 Versionierung & CI/CD](#-versionierung--cicd)
7. [🧪 Testgeräte & Breakpoints](#-testgeräte--breakpoints)
8. [📄 Lizenz & Kontakt](#-lizenz--kontakt)

---

## 🔧 Projektüberblick & Zielsetzung

Diese Website dient als interaktive Ergänzung zu klassischen Bewerbungsunterlagen.  
Sie ermöglicht:

- Einen modernen Überblick über Fähigkeiten & Projekte
- Direkte Kontaktaufnahme
- Live-Demo von Tech- & KI-Kompetenz (LLMs, Prompting)
- Mobile-first Design für Recruiter unterwegs

---

## 🧱 Projektstruktur

```bash
/
├── app/              # Next.js App-Routing
├── components/       # Reusable UI-Komponenten (Header, Footer, StickyNav)
├── public/           # Assets + release.txt
├── scripts/          # Hilfsskripte (z. B. Versionierung)
├── lib/              # Hilfsfunktionen (z. B. getReleaseVersion)
├── data/             # Strukturierte Inhalte (cv.json etc.)
├── .github/workflows # CI/CD via GitHub Actions

