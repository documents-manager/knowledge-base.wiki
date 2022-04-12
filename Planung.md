## Kurzbeschreibung

Bei Projekt handelt es sich um eine Dokumentenmanagementsystem für analoge Dokumente. Ziel soll sein, eingescannte Dokumente, die z.b. per Post kommen, systematisch abzulegen, sortieren, miteinander verknüpfen, sowie die Dokumente digital durchsuchbar zu machen. Dadurch soll eine zeitaufwändige, analoge Suche nach gedruckten Dokumenten in dicken Ordnern vermieden werden.

Hierzu soll eine Webanwendung, sowie REST-basiertem Backend implementiert, in der Dokumente (als PDF, Docx,...) hochgeladen werden können und mittels Labels gruppiert und mit Notizen/Beschreibungen versehen werden können.

Als weitere Ausbaustufe wäre die Anbindung von Diensten zur Volltextsuche (z.b. durch eine Elastic Search) und die Nutzung von OCR Diensten zur Erhöhung der Durchsuchbarkeit.


## Entwicklungsprozess

### Allgemeines

Der Entwicklungsprozess erfolgt mit agilen Methoden. Hierzu verwenden wir die Kanban-Methodik. Anforderungen an das System werden in ein Ticketsystem eingepflegt und inkrementell gemäß den Kanbanrichtlinien entwickelt, gereviewed und getestet.

Die ermittellten Anforderungen werden in User Stories übersetzt und im Ticketsystem einem Entwickler zugewiesen. Beginnt dieser mit der Entwicklung setzt er das Ticket auf "In Progress" und beendet seine Entwickung, in dem er seine Code inkl. Tests in einem Pull Request bereitstellt. Dieser wird dann von einer anderen Person gereviewed. Teilweise kann diese Entwicklung auch mit Pair-Programming umgesetzt werden.

Die Rollenvergabe zwischen Entwickler, Tester und Requirements Engineer kann dabei flexibel aber auch fest für einen gewissen Zeitraum sein. Hier ist insbesondere der fachliche Hintergrund der Teammitglieder zu berücksichtigen und sinnvoll einzusetzen.

### CASE Werkzeuge

Für dieses Projekt sollen folgende Werkzeuge und Tools verwendet werden:

- Entwickungsumgebung nach Wahl (Intellij, VSCode...)
  - Coderichtlinen & Styles sind jedoch zu vereinheitlichen ([Java Styleguide](https://google.github.io/styleguide/javaguide.html) / [Prettier](https://prettier.io))
- Diagramme sind mit Plantuml zu erstellen
- CI/CD wird über Github Actions bereitgestellt
- Ticketsystem/Kanban-Board ist ebenfalls in Github Projekten zu verwalten
- Testframeworks nach Eignung der verwendeten Technologien (JUnit...)
- Reqview zur Dokumentierung der Anforderungen

## Team

Das Team besteht aus zwei Mitgliedern:

#### Lennart Hallenberger

Lennart Hallenberger ist seit 2016 tätig in der Softwareabteilung in der Weber Maschinenbau GmbH. Die Haupttätigkeiten
umfassen Frontend-Entwicklung mit React, sowie die Entwicklung von Datenbanksystemen auf Basis von PostgreSQL. Dabei übernimmt er neben der
Umsetzung auch die Anforderungsanalyse und Abstimmung der Anforderungen mit den Stakeholdern.

Projektaufgaben:

- Requirements Engineering
- Dokumentation
- Frontend Entwicklung
- Tester

#### Florian Siepe

Florian Siepe ist seit 2016 bei den Viessmann Werken angestellt und beschäftigt sich dort insbesondere der Entwicklung und Wartung von Backendsystemen. Zu dem ihn bekannten Technologien zählen Java-Frameworks wie Spring Boot & Quarkus, als auch Relationen- und Graphdatenbanksysteme. Im Bereich der Frontendentwicklung hat er fundierte Kenntnisse in Angular.
 
Projektaufgaben:

- Backend Entwicklung
- Frontend Entwicklung
- CI/CD Verantwortlicher
- Tester

## Risikomanagement

Der größte Risikofaktor des Projekts ist die Verfügbarkeit der Teammitglieder. Die Gegenmaßnahme besteht aus einem Zeitplan, welcher Meilensteine des Projekts definiert. Des Weiteren werden regelmäßige Absprachen mit dem Betreuer der Universität gehalten um, den aktuellen Stand des Projekts zu besprechen.

## Zeitplan

### Zwischenziel Backend | 31.12.21
- Persistierung von Dokumenten und Daten (S3 Server)
- Verknüpfung der Dokumente mit Metadaten (Labels, Epics)
- Texterkennung (OCR) für hochgeladene Dokumente
- Volltextsuche mittels Elasticsearch

### Zwischenziel Frontend | 31.03.21
- Erstellung eines Mockups
- Dialog zum Hochladen neuer Dokumente
- Anpassen von Labels und Epics
- Möglichkeit zur Suche von Dokumenten anhand von Eingegebenen Begriffen
- Sortierung von Dokumenten anhand von Eigenschaften (Alphabetisch, Datum, Epic, etc.)

### Definition MVP (Minimum Viable Product) | Soll: 31.03.22, Ist: 12.04.2022
Zeitüberschreitung durch Fehleinschätzung der Verfügbaren Zeit nach dem Wintersemester 21/22.

- Upload und Speicherung von Dokumenten
- Einsicht der Dokumente mit Metadaten über Webinterface
- Sortierung der Dokumente durch Zuordnung von Labels und Epics
- Suchen von Dokumenten anhand verschiedener Eigenschaften (Titel, Inhalt, Label, Epic, Datum)

### Definition MLP (Minimum Lovable Product) | ---
- Dashboard: Zuletzt erstellt / geändert, Referenzen
- Filtern von Attributen in Suche
- Filtern von Attributen in Tabelle
- Eingebettete Ansicht von Assets
- Theming (dark/light mode)
- Mandantenfähigkeit
- Auto Tagging (Regelbasierte Abläufe) -> Ablage/Hinzufügen über FTP
- Erstellen von Dokumenten über E-Mail