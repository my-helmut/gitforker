# Projektbeschreibung: Git Fork Manager

## 1. Ziel des Projekts

Entwicklung einer plattformübergreifenden CLI-Anwendung in Python zur Verwaltung eigener Weiterentwicklungen bestehender öffentlicher GitHub-Repositories.

Die Anwendung soll es ermöglichen, ein beliebiges öffentliches GitHub-Repository als Ausgangspunkt zu verwenden und daraus ein eigenständiges Entwicklungsprojekt aufzubauen.

Dabei soll die Verbindung zum Originalprojekt erhalten bleiben, sodass dessen Weiterentwicklung jederzeit beobachtet und ausgewählte Änderungen in das eigene Projekt übernommen werden können.

Die Anwendung automatisiert die Einrichtung und Verwaltung der erforderlichen Git-Struktur.

**Grundprinzip:**

- Das Originalprojekt bleibt unverändert.
- Das eigene Projekt erhält einen eigenen `main`-Branch.
- Das Original wird als `upstream` eingebunden.
- Das eigene GitHub-Repository wird als `origin` eingebunden.
- Die eigene Weiterentwicklung ist der öffentlich sichtbare Standardstand des eigenen Repositories.

## 2. Zielplattform und Technologien

### Programmiersprache

Python 3.11 oder neuer.

### Plattformen

- Windows 10/11
- Linux
- macOS

### Technische Komponenten

- Python als Anwendungssprache.
- Git als externes Kommandozeilenwerkzeug.
- Typer für die CLI-Implementierung.
- Rich für formatierte Konsolenausgaben und Tabellen.
- Pydantic für Konfiguration und Datenmodelle.
- PyYAML oder TOML für persistente Projekteinstellungen.

Git wird grundsätzlich über `subprocess` aufgerufen. Dadurch bleiben sämtliche Git-Funktionen und deren Verhalten transparent und nachvollziehbar.

Git muss auf dem System installiert sein.

Die optionale Integration von GitHub erfolgt über die GitHub CLI (`gh`) beziehungsweise die GitHub API.

## 3. Grundlegendes Git-Konzept

Die Anwendung soll folgende Repository-Struktur einrichten:

### Originalprojekt

Beispiel:

`github.com/entwickler/projekt`

Das Original bleibt unverändert.

Der ursprüngliche Hauptbranch heißt beispielsweise `main`.

### Eigenes Projekt

Beispiel:

`github.com/eigener-benutzer/projekt`

Dieses Repository enthält die eigene Weiterentwicklung.

Der eigene Entwicklungsstand wird grundsätzlich im Branch `main` geführt.

### Lokale Repository-Struktur

```text
projekt/
│
├── main
│   └── Eigene Weiterentwicklung
│
├── origin
│   └── main
│       └── Eigenes GitHub-Repository
│
└── upstream
    └── main
        └── Originalprojekt
```

Wichtig:

`origin/main` und `upstream/main` sind lokale Remote-Tracking-Referenzen.

Sie sind keine zusätzlichen Branches im eigenen GitHub-Repository.

Der ursprüngliche Branch des Originalprojekts muss nicht umbenannt werden. Beide Repositories können unabhängig voneinander einen Branch namens `main` besitzen.

## 4. Funktionale Anforderungen

### 4.1 Neues Projekt einrichten

Die CLI soll einen interaktiven oder parametrisierten Einrichtungsprozess anbieten.

Beispiel:

```bash
gitfork init https://github.com/entwickler/projekt
```

Folgende Schritte sollen automatisiert werden:

1. GitHub-Repository analysieren.
2. Standardbranch des Originals ermitteln (nicht zwingend `main`).
3. Repository lokal klonen.
4. Eigenes GitHub-Repository bereitstellen.
5. Eigenes Repository als `origin` konfigurieren.
6. Original-Repository als `upstream` konfigurieren.
7. Einen eigenen lokalen Entwicklungsbranch `main` einrichten.
8. Den ursprünglichen Entwicklungsstand als Ausgangspunkt übernehmen.
9. Den eigenen `main` zum Default Branch des eigenen GitHub-Repositories machen.
10. Den eigenen `main` auf GitHub veröffentlichen.

**Wichtig zur GitHub-Integration:**

Es soll zwei Möglichkeiten geben:

- Ein bestehendes GitHub-Fork-Repository verwenden.
- Einen neuen Fork des Originalprojekts über GitHub erstellen.

Falls noch kein eigenes Repository existiert, soll die Anwendung einen Fork über die GitHub API oder `gh` erstellen können.

Die Anwendung muss dabei sicherstellen, dass der eigene `main` auf dem ursprünglichen Hauptbranch basiert und keine Änderungen des Originals verloren gehen.

Falls der Originalbranch anders heißt, beispielsweise `master`, muss dieser korrekt erkannt und behandelt werden.

### 4.2 Branch-Konfiguration

Die Anwendung soll folgende Konvention verwenden:

| Branch/Remote | Funktion |
|---|---|
| `main` | Eigene Weiterentwicklung |
| `origin/main` | Veröffentlichter eigener Entwicklungsstand |
| `upstream/main` | Aktueller Stand des Originals |
| `feature/*` | Eigene Feature-Entwicklungen |

Der ursprüngliche Hauptbranch muss nicht als zusätzlicher lokaler Branch erhalten bleiben. Er kann bei Bedarf als lokale Referenz angelegt werden.

Die Anwendung darf bestehende Branches nicht ungefragt löschen oder überschreiben.

### 4.3 Originalprojekt aktualisieren

Befehl:

```bash
gitfork fetch
```

Funktion:

- Änderungen des Originals abrufen.
- `upstream` aktualisieren.
- Den eigenen `main` nicht verändern.
- Eine Übersicht über neue Commits anzeigen.

### 4.4 Änderungen des Originals analysieren

Befehl:

```bash
gitfork status
```

Die Anwendung soll insbesondere folgende Informationen darstellen:

- Aktueller lokaler Branch.
- Aktueller Commit des eigenen `main`.
- Synchronisationsstand mit `origin/main`.
- Synchronisationsstand mit `upstream/main`.
- Anzahl der neuen Commits im Original.
- Anzahl der eigenen zusätzlichen Commits.
- Vorhandene lokale Änderungen.
- Nicht veröffentlichte Commits.
- Vorhandene Feature-Branches.

Zusätzlich soll eine verständliche Übersicht der Unterschiede zwischen Original und eigener Entwicklung angezeigt werden.

Beispiel:

```text
Repository: projekt

Original (upstream/main):
  Commit: abc1234

Eigene Entwicklung (main):
  Commit: def5678

Neue Commits im Original: 5
Eigene zusätzliche Commits: 12

Arbeitsverzeichnis: sauber
Origin: synchronisiert

Status: Original enthält neue Änderungen.
```

### 4.5 Änderungen aus dem Original übernehmen

Befehl:

```bash
gitfork merge-upstream
```

Funktion:

1. Änderungen des Originals abrufen.
2. Sicherstellen, dass der lokale Arbeitsstand sauber ist.
3. Den eigenen `main` auswählen.
4. `upstream/main` in den eigenen `main` integrieren.
5. Eventuelle Merge-Konflikte verständlich anzeigen.
6. Nach erfolgreichem Merge optional auf `origin` veröffentlichen.

Die Veröffentlichung muss standardmäßig eine separate Bestätigung erfordern.

Es darf kein automatisches Force-Push erfolgen.

Bei Merge-Konflikten soll die Anwendung den Vorgang kontrolliert abbrechen beziehungsweise den Konfliktzustand erhalten und Hinweise zur manuellen Auflösung geben.

### 4.6 Eigene Änderungen veröffentlichen

Befehl:

```bash
gitfork push
```

Funktion:

- Eigene Änderungen auf `origin/main` übertragen.
- Vorher den Synchronisationsstand prüfen.
- Nicht veröffentlichte Commits anzeigen.
- Vor dem Push eine Bestätigung ermöglichen.

### 4.7 Feature-Branches verwalten

Die Anwendung soll eigene Feature-Branches unterstützen.

Beispiele:

```bash
gitfork feature create new-export
gitfork feature list
gitfork feature merge new-export
gitfork feature delete new-export
```

Dabei gilt:

- Feature-Branches basieren standardmäßig auf dem eigenen `main`.
- Sie dürfen nicht automatisch mit dem Originalbranch verwechselt werden.
- Ein Feature wird erst nach ausdrücklicher Entscheidung in den eigenen `main` integriert.
- Die Anwendung zeigt an, ob ein Feature bereits in `main` enthalten ist.

### 4.8 Repository-Vergleich

Befehl:

```bash
gitfork compare
```

Die Anwendung soll die beiden Entwicklungsstände vergleichen.

Insbesondere:

```bash
git log main..upstream/main
git log upstream/main..main
```

Die Ergebnisse sollen übersichtlich dargestellt werden.

Zusätzlich soll ein Dateivergleich möglich sein:

```bash
git diff main...upstream/main
```

Ziel ist es, vor der Übernahme von Änderungen mögliche Konflikte und betroffene Dateien zu erkennen.

## 5. Konfiguration und Projektdaten

Jedes eingerichtete Projekt erhält eine eigene Konfigurationsdatei.

Beispiel:

`.gitfork/config.toml`

Mögliche Inhalte:

```toml
[project]
name = "projekt"
local_path = "."

[repository]
original_url = "https://github.com/entwickler/projekt"
fork_url = "https://github.com/eigener-benutzer/projekt"

[branches]
development = "main"
original = "main"

[remotes]
origin = "origin"
upstream = "upstream"

[github]
default_branch = "main"
```

Die tatsächlichen Branch-Namen und Repository-Adressen müssen dynamisch ermittelt werden.

GitHub-Zugangsdaten dürfen nicht in dieser Datei gespeichert werden.

Die Anwendung soll die GitHub-Authentifizierung über vorhandene `gh`-Anmeldungen oder einen geeigneten sicheren Authentifizierungsmechanismus verwenden.

## 6. Sicherheitsanforderungen

Folgende Regeln sind zwingend:

1. Das Original-Repository darf niemals verändert werden.
2. `upstream` ist grundsätzlich nur zum Lesen und Abrufen vorgesehen.
3. Die Push-Adresse von `upstream` soll deaktiviert beziehungsweise auf eine sichere Weise gegen versehentliche Pushes geschützt werden.
4. Kein automatisches Force-Push.
5. Keine ungefragte Löschung bestehender Branches.
6. Keine ungefragte Überschreibung lokaler Änderungen.
7. Vor destruktiven Operationen muss eine Bestätigung erfolgen.
8. Bei nicht sauberem Arbeitsverzeichnis müssen Merge-Operationen zunächst verhindert werden.
9. Bestehende Repository-Konfigurationen müssen vor Änderungen geprüft werden.
10. Git-Fehler müssen verständlich ausgegeben werden.

## 7. CLI-Befehlsübersicht

Vorgesehene Befehle:

| Befehl | Funktion |
|---|---|
| `gitfork init URL` | Neues Projekt einrichten |
| `gitfork status` | Projektstatus anzeigen |
| `gitfork fetch` | Original aktualisieren |
| `gitfork compare` | Original und eigene Entwicklung vergleichen |
| `gitfork merge-upstream` | Originaländerungen übernehmen |
| `gitfork push` | Eigene Änderungen veröffentlichen |
| `gitfork feature create NAME` | Feature-Branch erstellen |
| `gitfork feature list` | Feature-Branches anzeigen |
| `gitfork feature merge NAME` | Feature integrieren |
| `gitfork feature delete NAME` | Feature-Branch löschen |
| `gitfork config` | Projekteinstellungen anzeigen |
| `gitfork doctor` | Repository-Konfiguration prüfen |

## 8. Qualitätsanforderungen

- Plattformunabhängige Implementierung.
- Verständliche Fehlermeldungen.
- Aussagekräftige Statusanzeigen.
- Unterstützung interaktiver und nichtinteraktiver Verwendung.
- Automatisierte Tests.
- Keine unnötige Abhängigkeit von GitHub für lokale Git-Funktionen.
- Saubere Trennung zwischen CLI, Git-Operationen, GitHub-Integration und Konfigurationsverwaltung.
- Dokumentation mit Installationsanleitung und praktischen Beispielen.

## 9. Vorgeschlagene Projektstruktur

```text
gitfork/
│
├── pyproject.toml
├── README.md
│
├── src/
│   └── gitfork/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── git.py
│       ├── github.py
│       ├── repository.py
│       ├── comparison.py
│       ├── features.py
│       └── exceptions.py
│
└── tests/
    ├── test_git.py
    ├── test_repository.py
    ├── test_comparison.py
    └── test_config.py
```

## 10. Umsetzung in Entwicklungsphasen

### Phase 1 – Grundfunktionalität

- CLI-Grundgerüst.
- Git-Erkennung.
- Repository klonen.
- `origin` und `upstream` einrichten.
- Eigenen `main` initialisieren.
- Projektkonfiguration speichern.
- Statusanzeige.

### Phase 2 – GitHub-Integration

- GitHub-Authentifizierung.
- Fork-Erstellung über GitHub.
- Bestehenden Fork erkennen und verwenden.
- Default Branch konfigurieren.
- Eigenen Entwicklungsstand veröffentlichen.

### Phase 3 – Synchronisation und Vergleich

- Upstream-Fetch.
- Commit-Vergleich.
- Dateivergleich.
- Merge von Upstream.
- Konfliktbehandlung.

### Phase 4 – Erweiterte Verwaltung

- Feature-Branch-Verwaltung.
- Projektprüfung mit `doctor`.
- Erweiterte Statusanzeigen.
- Automatisierte Tests und Dokumentation.

## 11. Abnahmekriterien

Die Anwendung gilt als erfolgreich implementiert, wenn folgender Ablauf funktioniert:

1. Ein öffentliches GitHub-Repository wird angegeben.
2. Ein eigener Fork wird erstellt oder ein vorhandener verwendet.
3. Das Repository wird lokal eingerichtet.
4. Der eigene `main` enthält zunächst den Entwicklungsstand des Originals.
5. `origin` verweist auf das eigene GitHub-Repository.
6. `upstream` verweist auf das Original.
7. Der eigene `main` wird als Default Branch des eigenen GitHub-Repositories eingerichtet.
8. Eigene Änderungen können unabhängig vom Original entwickelt und veröffentlicht werden.
9. Neue Commits des Originals können abgerufen und angezeigt werden.
10. Ausgewählte Änderungen des Originals können in den eigenen `main` integriert werden.
11. Das Original bleibt während sämtlicher Operationen unverändert.

**Zentrales Entwicklungsziel:** Ein Entwickler soll mit wenigen CLI-Befehlen ein eigenes, öffentliches Entwicklungsprojekt auf Basis eines fremden Open-Source-Repositories einrichten und anschließend dauerhaft unabhängig weiterentwickeln können, ohne die Verbindung zum Originalprojekt zu verlieren.