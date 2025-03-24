# Stamp Documentation / Stamp Dokumentation

Welcome to the comprehensive documentation for **stamp** – a lightweight template tool written in Go that processes `.st` files by replacing placeholders with values from `.env` and YAML files.  
Willkommen zur umfassenden Dokumentation für **stamp** – ein leichtgewichtiges Template-Tool in Go, das `.st`-Dateien verarbeitet, indem Platzhalter durch Werte aus `.env`- und YAML-Dateien ersetzt werden.

---

## Table of Contents / Inhaltsverzeichnis

- [Introduction / Einführung](#introduction--einführung)
- [Installation / Installation](#installation--installation)
- [Usage / Anwendung](#usage--anwendung)
  - [Command-line Options / CLI-Optionen](#command-line-options--cli-optionen)
  - [Examples / Beispiele](#examples--beispiele)
- [Configuration / Konfiguration](#configuration--konfiguration)
- [Advanced Features / Erweiterte Funktionen](#advanced-features--erweiterte-funktionen)
- [FAQ / Häufig gestellte Fragen](#faq--häufig-gestellte-fragen)
- [Contributing / Mitwirken](#contributing--mitwirken)

---

## Introduction / Einführung

**English:**  
stamp is a lightweight command-line tool written in Go that allows you to process template files (`.st`) by replacing placeholders with values from environment files (`.env`) and YAML files. It supports advanced features like strict mode, dry-run mode, and self-test to help you ensure your configuration is correct.

**Deutsch:**  
stamp ist ein leichtgewichtiges CLI-Tool, das in Go geschrieben wurde und es ermöglicht, Template-Dateien (`.st`) zu verarbeiten, indem Platzhalter durch Werte aus `.env`-Dateien und YAML-Dateien ersetzt werden. Es unterstützt erweiterte Funktionen wie Strict Mode, Dry-Run und Self-Test, um sicherzustellen, dass deine Konfiguration korrekt ist.

---

## Installation / Installation

**English:**  
Clone the repository and build stamp:
```bash
git clone https://github.com/Reliable/stamp.git
cd stamp
go mod tidy
go build -o stamp main.go

Usage / Anwendung
Command-line Options / CLI-Optionen
English:

--env: Path to your .env file.

--yaml: Path to your YAML file.

--in: Template file to render.

--out: Output file for the rendered template.

--in-dir: Directory containing .st template files (for batch processing).

--out-dir: Directory where rendered templates will be saved (batch mode).

--strict: Enable strict mode to error on missing variables.

--dry-run: Display the rendered output in the terminal instead of writing to a file.

--self-test: Run a self-test to validate your configuration.

Deutsch:

--env: Pfad zur .env-Datei.

--yaml: Pfad zur YAML-Datei.

--in: Einzelne Template-Datei, die gerendert werden soll.

--out: Ausgabedatei für das gerenderte Template.

--in-dir: Verzeichnis, das .st-Templates enthält (für Batch-Verarbeitung).

--out-dir: Zielverzeichnis, in dem die gerenderten Templates gespeichert werden (Batch-Modus).

--strict: Aktiviert den Strict Mode, der einen Fehler ausgibt, wenn ein Platzhalter fehlt.

--dry-run: Zeigt den gerenderten Output im Terminal an, ohne in eine Datei zu schreiben.

--self-test: Führt einen Selbsttest aus, um die Konfiguration zu validieren.

Examples / Beispiele
English Examples:

Render a single template:

bash
Kopieren
./stamp --render --in template.st --out config.yaml --env .env --yaml context.yml
Batch process templates:

bash
Kopieren
./stamp --render --in-dir templates/ --out-dir output/ --env .env --yaml context.yml
Dry-run mode:

bash
Kopieren
./stamp --render --in template.st --dry-run --env .env --yaml context.yml
Run self-test:

bash
Kopieren
./stamp --self-test --in-dir templates/ --out-dir output/ --env .env --yaml context.yml
Deutsche Beispiele:

Einzelnes Template rendern:

bash
Kopieren
./stamp --render --in template.st --out config.yaml --env .env --yaml context.yml
Batch-Verarbeitung von Templates:

bash
Kopieren
./stamp --render --in-dir templates/ --out-dir output/ --env .env --yaml context.yml
Dry-Run-Modus:

bash
Kopieren
./stamp --render --in template.st --dry-run --env .env --yaml context.yml
Selbsttest ausführen:

bash
Kopieren
./stamp --self-test --in-dir templates/ --out-dir output/ --env .env --yaml context.yml
Configuration / Konfiguration
English:
stamp accepts two types of configuration files:

.env: A simple file with KEY=VALUE pairs.

YAML: A YAML file with structured data.

When both are provided, stamp merges them, with YAML values taking precedence in case of conflicts.

Deutsch:
stamp unterstützt zwei Arten von Konfigurationsdateien:

.env: Eine einfache Datei mit KEY=VALUE-Paaren.

YAML: Eine YAML-Datei mit strukturierten Daten.

Wenn beide Dateien angegeben werden, werden sie zusammengeführt. Dabei überschreibt der YAML-Inhalt bei Namenskonflikten den Wert aus der .env.

Advanced Features / Erweiterte Funktionen
Strict Mode / Strict Mode:
When enabled with --strict, stamp will error out if a placeholder in the template does not have a corresponding value in the merged configuration.
Strict Mode / Strict Mode (Deutsch):
Wird mit --strict aktiviert, gibt stamp einen Fehler aus, wenn ein Platzhalter im Template keinen entsprechenden Wert in der zusammengeführten Konfiguration hat.

Dry-run Mode / Dry-run-Modus:
Using --dry-run allows you to preview the rendered output in the terminal without writing to a file.
Dry-run-Modus (Deutsch):
Mit --dry-run wird der gerenderte Output im Terminal angezeigt, ohne dass eine Datei geschrieben wird.

Self-Test Mode / Self-Test-Modus:
The --self-test mode checks:

Whether an .env file is specified and can be loaded.

Whether a YAML file is specified and can be parsed.

Whether template files exist in the specified directory.

Whether the templates render successfully with the provided configuration.

Whether the output directory is writable.

Self-Test-Modus (Deutsch):
Der --self-test-Modus prüft:

Ob eine .env-Datei angegeben und geladen werden kann.

Ob eine YAML-Datei angegeben und korrekt geparst werden kann.

Ob im angegebenen Template-Ordner Dateien vorhanden sind.

Ob die Templates mit der bereitgestellten Konfiguration erfolgreich gerendert werden.

Ob das Ausgabe-Verzeichnis beschreibbar ist.

FAQ / Häufig gestellte Fragen
Q: What happens if I don’t specify an .env or YAML file?
A: stamp will proceed with an empty configuration, but the self-test will warn you that no data source was provided.

F: Was passiert, wenn ich keine .env oder YAML-Datei angebe?
A: stamp verwendet dann eine leere Konfiguration. Der Selbsttest wird dich warnen, dass keine Datenquelle angegeben wurde.

Contributing / Mitwirken
Contributions are welcome! Please feel free to submit issues or pull requests to improve stamp. For detailed guidelines, please refer to our CONTRIBUTING.md file (to be created).
Beiträge sind willkommen! Reiche gerne Issues oder Pull Requests ein, um stamp zu verbessern. Weitere Details findest du in unserer CONTRIBUTING.md (wird noch erstellt).

This documentation is available in both English and German to cater to an international audience.
