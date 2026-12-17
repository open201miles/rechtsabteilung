# Beitragsrichtlinie / Contributing Guide

## Deutsch

Vielen Dank für dein Interesse, zu `open201miles/rechtsabteilung` (`law-checker`) beizutragen!

### Wichtige Sicherheits- und Datenschutzgrenze

Bitte füge **niemals** reale Fallunterlagen, Klarnamen, Aktenzeichen, Schriftsätze oder generierte Gutachten aus echten Rechtsangelegenheiten in Issues, Kommentare oder Pull Requests ein (siehe [`SECURITY.md`](SECURITY.md)). Nutze ausschließlich minimale, frei erfundene Beispielsachverhalte.

### Wie du beitragen kannst

1. **Fehler melden:** Erstelle ein Issue mit dem Label `bug` und einem synthetischen Minimalbeispiel.
2. **Verbesserung vorschlagen:** Erstelle ein Issue mit dem Label `enhancement` oder `documentation`.
3. **Code oder Dokumentation beitragen:** Reiche einen Pull Request gegen `main` ein.

### Lokale Qualitäts- und Prüfgates vor einem Pull Request

1. Repository klonen und in einer isolierten Umgebung installieren:
   ```bash
   git clone https://github.com/open201miles/rechtsabteilung.git
   cd rechtsabteilung
   python -m venv .venv
   pip install -e ".[dev]"
   ```
2. Linter, Bytecode-Prüfung und Testsuite ausführen:
   ```bash
   python -m compileall -q .
   ruff check --no-cache .
   python -m pytest -ra -v
   ```
3. Bei Änderungen an den `README*.md`-Sprachfassungen die 11-Sprachen-Parität, Überschriftenanker (`#sec-01`..`#sec-18`), Mermaid-Syntax und echte UTF-8-Kodierung wahren.

### Lizenzhinweis

Mit dem Einreichen eines Pull Requests erklärst du dich einverstanden, dass dein Beitrag unter der [MIT-Lizenz](LICENSE) dieses Projekts bereitgestellt wird.

---

## English

Thank you for your interest in contributing to `open201miles/rechtsabteilung` (`law-checker`)!

### Mandatory Privacy & Case-Data Boundary

**Never** include real legal case material, personal names, docket numbers, correspondence, or generated assessments from real matters in issues, comments, or pull requests (see [`SECURITY.md`](SECURITY.md)). Always reduce reports to minimal, fictional examples.

### How to Contribute

1. **Report bugs:** Open an issue with the `bug` label using a synthetic minimal example.
2. **Suggest improvements:** Open an issue with the `enhancement` or `documentation` label.
3. **Contribute code or documentation:** Submit a pull request targeting `main`.

### Local Quality Gates Before Submitting a PR

1. Clone the repository and install in an isolated virtual environment:
   ```bash
   git clone https://github.com/open201miles/rechtsabteilung.git
   cd rechtsabteilung
   python -m venv .venv
   pip install -e ".[dev]"
   ```
2. Run bytecode compilation, linter, and contract/unit tests:
   ```bash
   python -m compileall -q .
   ruff check --no-cache .
   python -m pytest -ra -v
   ```
3. When editing `README*.md` guides, preserve 11-language World-Set structural parity, `#sec-01`..`#sec-18` anchors, valid Mermaid syntax, and clean UTF-8 encoding without hardcoded local paths or credentials.

### Licensing

Unless stated otherwise, pull requests are submitted under the repository's [MIT License](LICENSE).
