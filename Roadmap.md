# 🧠 Roadmap: KI-Assistenzsystem für MP-Website

> Ziel: Ein interaktives, GPT-gestütztes Modul auf der Bewerbungswebsite, das Besucher:innen ermöglicht, direkt mit dem Profil zu interagieren (z. B. Fragen stellen, Skills analysieren, Lebenslauf abfragen).

---

## 🚦 Phase 1 – Basisstruktur & Mock-Modus

**Ziel:** Grundlegende UI & Architektur aufbauen. Fokus auf Mock-Version ohne GPT-Anbindung.

| Aufgabe                                          | Status     |
|--------------------------------------------------|------------|
| `KIAssistant.tsx` Komponente erstellen           | ⬜️ Todo     |
| Tabs: Chat / Analyse / CV                        | ⬜️ Todo     |
| Eingabefeld & Antwortbereich (UI/UX)             | ⬜️ Todo     |
| Mock-Modus (statische Antworten)                 | ⬜️ Todo     |
| Demo-Inhalte für Chat & Analyse vorbereiten      | ⬜️ Todo     |

---

## 🔗 Phase 2 – GPT-Anbindung & Live-Chat

**Ziel:** GPT-Integration für offene Fragestellung zu Werdegang, Skills und Projekten.

| Aufgabe                                           | Status     |
|---------------------------------------------------|------------|
| OpenAI API-Key einbinden (`.env.local`)           | ⬜️ Todo     |
| API-Route `api/ask` für Chat                      | ⬜️ Todo     |
| Live-/Mock-Umschaltung                            | ⬜️ Todo     |
| Ladeanimation & Typing-Feedback                   | ⬜️ Todo     |
| Prompt-Logik für Chat-Use-Case                    | ⬜️ Todo     |

---

## 📊 Phase 3 – Skill- & Projektanalyse

**Ziel:** GPT erzeugt TL;DR-Zusammenfassungen, Skill-Bewertungen & Empfehlungen.

| Aufgabe                                           | Status     |
|---------------------------------------------------|------------|
| API-Route `api/analyse-skill`                    | ⬜️ Todo     |
| Skills/Categories an GPT übergeben               | ⬜️ Todo     |
| GPT-Antwort: Zusammenfassung + Bewertung         | ⬜️ Todo     |
| Ergebnis-Box oder Markdown-Ausgabe               | ⬜️ Todo     |

---

## 📄 Phase 4 – Lebenslaufanalyse via JSON + GPT

**Ziel:** Strukturierter CV (z. B. `cv.json`) wird GPT-lesbar und analysierbar.

| Aufgabe                                           | Status     |
|---------------------------------------------------|------------|
| Datei `data/cv.json` erstellen                   | ⬜️ Todo     |
| API-Route `api/cv-query`                         | ⬜️ Todo     |
| Beispiel-Buttons oder Dropdown für Prompts       | ⬜️ Todo     |
| GPT-Antworten analysieren gezielt CV-Inhalte     | ⬜️ Todo     |

---

## 🧪 Phase 5 – Feinschliff & UX

**Ziel:** Letzte Optimierungen für saubere Nutzerführung und mobile Nutzung.

| Aufgabe                                           | Status     |
|---------------------------------------------------|------------|
| Responsive Layout auf allen Breakpoints           | ⬜️ Todo     |
| Lade-/Fehlermeldungen                             | ⬜️ Todo     |
| Hinweistext im Demo-Modus                         | ⬜️ Todo     |
| Optional: Upload für PDF-Lebenslauf               | ⬜️ Optional |
| Optional: Mini-Prompt-Coach (LLM Playground)      | ⬜️ Optional |

---

## 🏁 Abschlussziele

- [ ] Demo-Link mit aktiver GPT-Komponente
- [ ] Integration auf Hauptseite oder eigene Subpage
- [ ] Releasetag + Wiki-Update + Showcase

---

**Letztes Update:** 2025-03-31  
**Verantwortlich:** [Marco Puric](https://github.com/MarcoPuric)

