## Architektur

![Architektur Diagramm](https://github.com/documents-manager/knowledge-base/blob/main/diagrams/archtecture.png)

## Verwendete Technologien

### Datenbankparadigma

#### Relational vs NoSQL

Neben relationalen Datenbanksystemen existieren diverse weitere Datenbankparadigma gesammelt unter dem Begriff "NoSQL" z.B. Key-Value, dokumentbasiert oder Graphdatenbanken. Für den Dokumentenmanager sind eine Reihe von Entitäten zu berücksichtigen, welche sich jeweils referenzieren/miteinander verknüpft sind. Hier gilt es das geeigneteste Paradigma zu wählen.

Infrage kommende Datenbankparadigma:

*Relational*

- Erlaubt das Verknüpfen verschiedener Entitäten
- Kann referenzielle Integrität sicherstellen (ACID-Prizip)
- Ausgereifte Tool-Unterstützung
- Struktur durch festes Schema
- Such-/Filterbarkeit orientiert sich strikt am Schema -> Freitextsuche nur sehr eingeschränkt

*Graph*

- Für flexibel strukturierte, jedoch stark vernetzte Daten geeignet
  - Hier nicht anwendbar. Struktur ist fix

*Dokumentenbasiert*

- Datenstruktur kann dynamisch komplex sein
- Lose strukturiert
- Kein Schema
- Fehlende Normalisierung kann zu Redundanzen führen

**Fazit**

Aufgrund der festen Struktur und Integritätseingenschaften bei gleichzeitig guter Werkzeugunterstützung stellen relationale Datenbanken einen geeigneten Datenbanksystem zur Verwaltung der Dokumente. Hierfür soll [PostgreSQL](https://www.postgresql.org) als freies Datenbanksystem eingesetzt werden. Gleichzeitig ist eine relationale Datenbank nur stark eingeschränkt für unstrkuturierte Suchen, wie sie bei Freitextsuchen entstehen, geeignet, sodass Dokumentenbasierte Systeme ihre Stärken ausspielen. Daher wird für die Suche von Dokumenten [ElasticSearch](https://www.elastic.co/) eingesetzt. Diese wird ergänzt durch [Tesseract](https://github.com/tesseract-ocr/tessdoc/) und [Apache Tika](https://tika.apache.org).

## Backend

Das Backendsystem soll eine REST-Schnittstelle für den Client bereitstellen, über die Dokumente im System verwaltet werden können, sowie gesucht werden können.

Aufgrund des technischen Hintergrunds und der Erfahrung der Teammitglieder soll hierbei auf Java basierende Technologien zurückgegriffen werden. Hier zählen zu den bekanntesten Frameworks

- [Spring Boot](https://spring.io/projects/spring-boot)
- [Quarkus](https://quarkus.io)

### Spring Boot

- Framework zur Entwicklung von Webanwendungen
- Folgt "Convention over Configuration" Ansatz
- Bildet breites Spektrum am Use-Cases im Webbereich ab (DB, Security...)
- Ausgreift und vielfach genutzt 
- Teilweise schwegewichtige Lösung mit hohen Resourceverbrauch
  - Eingebetteter Webserver
  - Konfiguration/Initialisierung des Frameworks zur Laufzeit
  - Oft wird nur ein Teil des Feature-Sets genutzt

### Quarkus

- Leichtgewichtiges Framework zur Entwicklung von containerbasierte Microserviceumgebungen
- Verfolgt "Container-first" Ansatz
  - Benötigte Libraries/Funktionalität muss bei Bedarf explizit hinzugefügt werden
  - -> Geringer Resourceverbrauch
- Kleiner Funktionsumfang als Spring Boot

Basierend auf dieser (kurzen und unvollständigen) Einschätzung wird für das Projekt Quarkus eingesetzt.

## Frontend

Das Frontend soll als Single-Page-Application (SPA) entickelt werden. Hier sind folgende Javascript Frameworks & Libraries etabiert und daher relevant:

- [Angular](https://angular.io)
- [React](https://reactjs.org)
- [Vue.js](https://vuejs.org)

Aufgrund der bisherigen Erfahrung der Teammitglieder mit React & Angular soll Angular eingesetzt werden. Im Vergleich zu React, welches zunächst lediglich eine Library zur Implementierung des MVC-Patterns ist und daher lediglich ein Grundgerüst bietet, sodass es durch viele weitere Bibliotheken (z.b. Routing) manuell erweitert werden muss, während Angular selbst als Framework diese Funktionalitäten bereits mitbringt. 