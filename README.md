# ADHS Ernaehrungs Planer

Skill-Name: `adhs-ernaehrungs-planer`

## Beschreibung

Verwende diesen Skill, um ADHS-freundliche Leitfaeden fuer gesunde Ernaehrung, Vorlagen zur Essensplanung, Einkaufslisten, Vorratskammer-Systeme und Routine-Checklisten fuer Erwachsene zu erstellen. Dieser Skill verwandelt Ueberforderung beim Thema Essen, ausgelassene Mahlzeiten und chaotische Routinen in einfache, praktische Gesundheitsplaene mit Sicherheitserinnerungen und klaren naechsten Schritten.

Nicht verwenden fuer medizinische Diagnosen, personalisierte Diaettherapie, Essstoerungsbehandlung, Gewichtsverlustversprechen, Notfaelle oder Ersatz fuer aerztliche, ernaehrungsmedizinische oder psychotherapeutische Beratung.

## Dateien

```text
adhs-ernaehrungs-planer/
|-- SKILL.md
|-- README.md
|-- agents/openai.yaml
|-- assets/
|   |-- grocery-list-template.md
|   |-- pantry-system-template.md
|   |-- routine-checklist-template.md
|   `-- weekly-meal-plan-template.md
|-- references/
|   |-- adhs-friendly-output-guide.md
|   |-- evidence-and-safety.md
|   `-- output-playbook.md
`-- scripts/
    `-- render_templates.py
```

## Was der Skill erzeugt

- 1-Tages-, 3-Tage- und Wochenplaene
- Einkaufslisten mit Muss/Nice/Backup-Kategorien
- Notfallmahlzeiten fuer sehr niedrige Energie
- Vorratskammer- und Kuehlschrankzonen
- Meal-Prep-Minischritte
- Morgen-, Mittag-, Abend- und Einkaufsroutinen
- Sicherheits-Reminder fuer Reste, Allergien und fachliche Grenzen

## Beispiel

```text
Erstelle mir fuer die naechsten 3 Tage einen ADHS-freundlichen Essensplan. Ich habe wenig Energie, eine Mikrowelle, esse vegetarisch und vergesse oft Mittagessen.
```

## Sicherheitsposition

Der Skill unterstuetzt Organisation und allgemeine Gesundheitsbildung. Bei medizinischen Bedingungen, Essstoerungsrisiko, starker Restriktion, Allergien, Schwangerschaft, Stillzeit, Medikamentenproblemen oder akuten Symptomen soll er klar zu fachlicher Hilfe raten.
