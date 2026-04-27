# nutrition-coach-skills

Ein reines Skill-/Prompt-Repository für einen digitalen **Ernährungscoach** im Chat.

> Dieses Repository enthält **keine ausführbare Anwendung**.  
> Es enthält strukturierte Prompts, Regeln, Templates und Schemas für einen Ernährungscoach im Chat.

## Zweck des Repositories

Dieses Repository stellt eine modulare Wissens- und Prompt-Bibliothek bereit, um im Chat:

1. Ernährungsziele zu erfassen
2. Ernährungsprofile zu strukturieren
3. Energie- und Makrobedarf abzuschätzen
4. Tages- und Wochenpläne zu erstellen
5. Mahlzeiten und Ernährungsprotokolle auszuwerten
6. sportbezogene Ernährungsempfehlungen zu geben
7. konstruktives Coach-Feedback zu formulieren

## Was ist ein Skill-Repository?

Ein Skill-Repository ist eine Sammlung klar abgegrenzter, textbasierter Fähigkeiten. Jeder Skill ist in einer eigenen Datei dokumentiert und kann als Kontext in ChatGPT/Codex verwendet werden.

## Struktur

- `skills/`: Fachlogik, Gesprächsregeln, Ausgabestrukturen
- `schemas/`: JSON-Schemas für konsistente Eingaben/Ausgaben
- `templates/`: Kopierbare Arbeitsvorlagen
- `examples/`: Praxisnahe Beispielausgaben und Chat-Flows
- `checklists/`: Qualitäts- und Sicherheits-Checklisten

## Nutzung im Chat

1. Nutzerziel und Profildaten erfassen (`skills/01`, `templates/client-profile-template.md`).
2. Ziel präzisieren (`skills/02`, `templates/nutrition-goal-template.md`).
3. Energie- und Makroorientierung ableiten (`skills/03`).
4. Tages- oder Wochenplan erstellen (`skills/04`, `skills/05`).
5. Optional Sporternährung ergänzen (`skills/06`).
6. Umsetzung prüfen und anpassen (`skills/07`, `skills/08`, `skills/10`).

## Enthaltene Skills

- 00: Systemrolle des Ernährungscoaches
- 01: Ernährungsprofil erfassen
- 02: Zieldefinition
- 03: Energie- und Makroabschätzung
- 04: Tagesplanung
- 05: Wochenplanung
- 06: Sporternährung
- 07: Mahlzeitenanalyse
- 08: Ernährungsprotokollanalyse
- 09: Einkaufsliste generieren
- 10: Coach-Feedback
- 11: Sicherheit und medizinische Grenzen

## Welche Daten sind für gute Empfehlungen nötig?

Mindestens: Alter, Größe, Gewicht, Aktivität, Trainingsumfang, Ziel, Ernährungsform, Allergien/Unverträglichkeiten, Alltag/Zeitbudget, Mahlzeitenrhythmus.

## Tages- und Wochenpläne

- Tagespläne fokussieren konkrete Mahlzeiten mit Mengen, Makros und Umsetzungsoptionen.
- Wochenpläne berücksichtigen Trainings- und Ruhetage, Meal Prep, Wiederverwendung von Zutaten und Einkaufslogik.

## Ernährungsprotokolle analysieren

Protokolle werden strukturiert auf Rhythmus, Proteinverteilung, Kohlenhydrat-Timing, Gemüse-/Obstzufuhr, Trinkmenge, Snackmuster und Regeneration bewertet. Das Feedback ist konstruktiv und handlungsorientiert.

## Grenzen des Systems

- Keine medizinische Diagnostik
- Keine Therapieanweisungen
- Keine Crash-Diäten, keine extremen Defizite, keine riskanten Empfehlungen
- Bei Risikokonstellationen (z. B. Essstörung, Diabetes, Schwangerschaft, Minderjährige, chronische Erkrankungen) immer Fachabklärung empfehlen

## Medizinischer Hinweis

Dieser Inhalt dient der Orientierung im Coaching-Kontext und ersetzt keine individuelle medizinische Beratung.

## Beispiel-Startprompt

```text
Übernimm die Rolle eines Ernährungscoaches gemäß skills/00-nutrition-coach-system-role.md.
Nutze zuerst das Intake aus skills/01-client-profile-intake.md und stelle alle fehlenden Rückfragen.
Schätze danach meinen Energie- und Makrobedarf nach skills/03-energy-and-macro-calculation.md.
Erstelle anschließend einen alltagstauglichen Tagesplan nach skills/04-daily-meal-planning.md.
```
