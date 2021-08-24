## Architektur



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

Aufgrund der festen Struktur und Integritätseingenschaften bei gleichzeitig guter Werkzeugunterstützung stellen relationale Datenbanken einen geeigneten Datenbanksystem zur Verwaltung der Dokumente. Hierfür soll [PostgreSQL](https://www.postgresql.org) als freies Datenbanksystem eingesetzt werden. Gleichzeitig ist eine relationale Datenbank nur stark eingeschränkt für unstrkuturierte Suchen, wie sie bei Freitextsuchen entstehen, geeignet, sodass Dokumentenbasierte Systeme ihre Stärken ausspielen. Daher wird für die Suche von Dokumenten [ElasticSearch](https://www.elastic.co/) eingesetzt.

## Backend

Das Backendsystem soll eine REST-Schnittstelle für den Client bereitstellen, über die Dokumente im System verwaltet werden können, sowie gesucht werden können.

Aufgrund des technischen Hintergrunds und der Erfahrung der Teammitglieder soll hierbei auf Java basierende Technologien zurückgegriffen werden. Hier zählen zu den bekanntesten Frameworks

- Spring Boot
- Quarkus

### Spring Boot

