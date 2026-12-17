# Kevin Marinho da Silva

Für [Campus Performance](https://www.campus-performance.com/) habe ich die Produktidee entwickelt, die Funktionen festgelegt und die Oberfläche gestaltet. Von der ersten Idee bis zur Veröffentlichung habe ich die Umsetzung gesteuert. Den Großteil des Codes in **TypeScript, React und Next.js** haben Claude Code und Codex erzeugt.

## Campus Performance

Vor einer Klausur möchte ich wissen, welche Kapitel noch offen sind, wo die passenden Unterlagen liegen und wie viel Zeit ich schon investiert habe. Campus Performance verbindet dafür Lernplanung, Materialien, Karteikarten und einen Lerntimer.

Für das Backend nutze ich **Supabase mit PostgreSQL, Auth, Row Level Security und Storage**. Ein Beispiel für das Zusammenspiel der Komponenten ist die Synchronisierung. Wenn Laptop und Tablet denselben Lernplan bearbeiten, prüft die Datenbank beim Speichern die erwartete Version. So erkennt die App veraltete Änderungen, bevor sie einen neueren Stand überschreiben.

[Projekt, Screenshots und Architektur](https://github.com/Kmds665/campus-performance-showcase#readme) · [Zur Anwendung](https://www.campus-performance.com/)

## KI und Entwicklung

Ich nutze Claude Code und Codex täglich. Ein Beispiel aus Campus Performance zeigt, wie sich eine Anforderung überprüfen lässt. Sobald die Suche eine ausgewählte Datei ausblendet, bleibt die Markierung erhalten. Die Aktion „Favorisieren“ betrifft nur die sichtbaren ausgewählten Dateien.

Der Produktcode ist privat. Für das öffentliche Showcase hat Codex eigenständige Beispiele und Tests erstellt. Sie zeigen ausgewählte technische Fragen aus dem Projekt.

- [Lernziele mit React und Supabase](https://github.com/Kmds665/campus-performance-showcase/blob/main/LERNZIELE.md) – Wie bleiben die Daten zweier Konten getrennt?
- [Timer und Tests](https://github.com/Kmds665/campus-performance-showcase/blob/main/timer.test.ts) – Wie bleibt die Restzeit korrekt, wenn der Browser eine Aktualisierung verzögert?

## Weitere Projekte

Bei beiden Demos haben KI-Werkzeuge die Programmierung übernommen.

- [Personal OS Dashboard](https://github.com/Kmds665/personal-os-dashboard) – Interaktive Offline-Demo für Tagesplanung, Aufgaben und verknüpfte Markdown-Notizen mit fiktiven Daten.
- [Intel Mac Utilities](https://github.com/Kmds665/intel-mac-utilities-showcase#readme) – Eine konfigurierbare Floating Island für macOS Ventura auf Basis von Vorssaint Utils. Die [Offline-Demo (ZIP)](https://github.com/Kmds665/intel-mac-utilities-showcase/raw/refs/heads/main/Intel-Mac-Utilities-Demo.zip) zeigt, wie sich Zwischenablage, Kalender und Ton direkt am Bildschirmrand bedienen lassen.
