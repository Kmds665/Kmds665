# Kevin Marinho da Silva

Ich entwickle Webanwendungen mit **TypeScript, React und Next.js**. Bei meinem eigenen Projekt Campus Performance habe ich mit KI-Unterstützung eine Lernplattform von der Idee bis zur Veröffentlichung umgesetzt. Für das Backend nutze ich **Supabase mit PostgreSQL, Auth, Row Level Security und Storage**.

## Campus Performance

Studierende können Unterlagen nach Modulen ordnen, Lerneinheiten planen und den eigenen Fortschritt verfolgen. Eine technische Herausforderung dabei ist die Synchronisierung. Was passiert, wenn zwei Geräte denselben Lernplan bearbeiten? Eine Versionsprüfung in PostgreSQL schützt neuere Änderungen vor dem Überschreiben.

[Projekt, Screenshots und Architektur](https://github.com/Kmds665/campus-performance-showcase#readme) · [Zur Anwendung](https://www.campus-performance.com/) · [Lernziele mit React und Supabase](https://github.com/Kmds665/campus-performance-showcase/blob/main/LERNZIELE.md)

## Weitere Projekte

- [Personal OS Dashboard](https://github.com/Kmds665/personal-os-dashboard) verbindet Tagesplanung, Aufgaben und verknüpfte Markdown-Notizen. Die öffentliche Demo verwendet fiktive Daten.
- [Floating Island](https://github.com/Kmds665/floating-island) zeigt eine kompakte Musiksteuerung für macOS. Ein Klick öffnet die Ansicht mit Zeitleiste und Wiedergabesteuerung.

## Wie ich arbeite

Ich nutze Claude Code und Codex für Planung, Umsetzung und Prüfung. Vor einer Änderung beschreibe ich das erwartete Verhalten. Beim [Lerntimer](https://github.com/Kmds665/campus-performance-showcase/blob/main/timer.ts) sollen nach zwölf Minuten im Hintergrund noch 13 von 25 Minuten bleiben. Mit [automatisierten Tests](https://github.com/Kmds665/campus-performance-showcase/blob/main/timer.test.ts) lässt sich das auch bei verzögerten Browser-Updates überprüfen.

Die öffentlichen Codeproben sind mit Codex entstanden. Der Quellcode von Campus Performance bleibt privat.
