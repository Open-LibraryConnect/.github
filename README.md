# Open Library Connect – Dokumentation

Dieses Repository ist ein reines Dokumentationsprojekt für **Open Library Connect**, aufgebaut mit [JetBrains Writerside](https://www.jetbrains.com/writerside/).

## Projektstruktur

```text
.
├── Writerside/
│   ├── cfg/
│   │   └── buildprofiles.xml  # Build-Profile für den Export
│   ├── images/                # Bilder, Screenshots und Diagramme
│   ├── topics/                # Dokumentationsinhalte (.md oder .topic)
│   │   └── overview.md        # Start- und Übersichtsseite
│   ├── c.list                 # Kategorienliste für Verweise ("See also")
│   ├── olc.tree               # Inhaltsverzeichnis (TOC-Hierarchie)
│   ├── v.list                 # Projektweite Variablen
│   └── writerside.cfg         # Zentrale Writerside-Konfiguration
├── LICENSE
└── README.md
```

## Bearbeitung & Vorschau

1. **Writerside / JetBrains IDEs**:
   - Öffne dieses Projekt in der Standalone-Anwendung [Writerside](https://www.jetbrains.com/writerside/) oder in einer beliebigen JetBrains IDE (z. B. IntelliJ IDEA, GoLand, PyCharm) mit dem Writerside-Plugin.
   - Über das Tool-Fenster **Writerside** lässt sich die Dokumentation verwalten, neue Topics anlegen und eine Live-Vorschau im integrierten Viewer oder Browser öffnen.

2. **Dokumentation erweitern**:
   - Neue Seiten als Markdown- (`.md`) oder Semantic-Markup-Dateien (`.topic`) im Verzeichnis `Writerside/topics/` erstellen.
   - Die Seiten im Inhaltsverzeichnis `Writerside/olc.tree` über `<toc-element topic="meine-seite.md"/>` einhängen.
   - Wiederkehrende Begriffe oder Variablen in `Writerside/v.list` pflegen und im Text über `%variablenname%` einbinden.

## Build & Bereitstellung

Die Dokumentation kann lokal oder automatisiert in CI/CD-Pipelines (z. B. via GitHub Actions mit der offiziellen `JetBrains/writerside-github-action`) als statische Website oder PDF gebaut und veröffentlicht werden.
