# Security Policy / Sicherheitsrichtlinie

> **Response times:** This is a small open-source project. All response times named in this repository are goals, not commitments.
>
> **Antwortzeiten:** Dies ist ein kleines Open-Source-Projekt. Alle in diesem Repository genannten Antwortzeiten sind Ziele, keine Zusagen.

This repository contains prompts, a statute registry and a fetch tool. It ships
no server, no hosted service and no AI model. The security surface that matters
here is therefore less about the code and more about **what users put into it**:
legal matters routinely carry personal data, business secrets and privileged
correspondence.

## Supported Versions

| Version | Supported | Notes |
| ------- | --------- | ----- |
| `0.2.x` | :white_check_mark: | Current active release branch (`main`) |
| `< 0.2` | :x: | Legacy development tags — please upgrade |

## Confidential Material — What Stays Local

The tool itself sends nothing to the authors. Local directories hold whatever you
feed in or generate, and all of them are excluded from version control:

| Path | Content | Tracked? |
|---|---|---|
| `_gutachten/` | your generated assessments, including the underlying facts | no (`.gitignore`) |
| `_data/gesetze/` | statute texts fetched from official sources | no (`.gitignore`) |
| `config.local.json` | local overrides, e.g. paths to your own knowledge base | no (`.gitignore`) |

Verify this before you commit: `git status --porcelain` should never list a file
from `_gutachten/`. If it does, do not commit — check `.gitignore` first.

## The Real Exposure: Your Model Provider

`law-checker` runs inside **your** LLM environment. Everything you paste into a
prompt goes wherever that environment sends it.

- Running against a cloud model means your facts reach that provider. Do not
  paste unredacted legal correspondence, health data, client matters or
  anything under a duty of confidentiality into a third-party model without
  checking its terms first.
- Minimise before you prompt: redact names, addresses, case numbers and
  identifiers wherever the legal question does not depend on them.
- Statute texts are public; your facts are not. Only the latter needs care.

## Never in a GitHub Issue

Do not put real case material — documents, letters, names, case numbers,
generated assessments — into issues, discussions or pull requests. Reduce the
problem to a minimal, invented example. Anything posted there is public and
permanent.

## Reporting a Vulnerability

Please report security issues responsibly:

1. **Do not publish vulnerability details in a public issue.**
2. **GitHub Private Vulnerability Reporting (Preferred):** Use [Report a vulnerability](https://github.com/open201miles/rechtsabteilung/security/advisories/new) on this repository to submit a confidential report.
3. **Fallback if the link above shows no reporting form** (private reporting not yet enabled for this repository): open a [detail-free security contact request](https://github.com/open201miles/rechtsabteilung/issues/new?title=Security%20contact%20request) containing **only** the words `"Security contact request"` — no vulnerability details, exploit steps, logs, paths or case data. A maintainer will then arrange a private channel.
4. There is currently no monitored security e-mail mailbox; please do not report by e-mail and never include sensitive facts or exploit details in a public issue.

### Response Targets

- **Acknowledgment:** Maintainers aim to acknowledge valid reports within **48 hours**.
- **Initial Assessment & Triage:** Within **5 business days**.
- **Remediation & Advisory:** Coordinated fix and advisory publication. These are best-effort maintainer working targets, not a contractual service-level guarantee.

Relevant findings include: a path that writes assessment content outside the ignored directories, a registry entry pointing at a non-official source, or a change that causes local data to be committed or transmitted.

## Out of Scope

Legal accuracy is not a security matter. The tool produces a **first-look orientation and no legal advice**; incorrect, incomplete or outdated legal conclusions are a documented limitation (see `README.md`), not a vulnerability. Statute texts age — re-run `_tools/gesetze_fetch.py` before relying on them.

---

## Sicherheitsrichtlinie (Deutsch)

Dieses Repository enthält Prompts, eine Gesetzes-Registry und ein Abrufwerkzeug. Es betreibt keinen externen Server und kein Cloud-Backend. Das relevante Sicherheitsrisiko betrifft daher die Vertraulichkeit verarbeiteter Rechtsdaten und Fakten.

### Unterstützte Versionen

| Version | Unterstützt | Anmerkung |
| ------- | ----------- | --------- |
| `0.2.x` | :white_check_mark: | Aktueller Entwicklungs- und Release-Zweig (`main`) |
| `< 0.2` | :x: | Veraltet — bitte auf aktuelle Version aktualisieren |

### Vertrauliche Inhalte & Lokale Datenhaltung

Das Werkzeug selbst übermittelt keine Daten an die Autoren. Bewertungsdaten verbleiben lokal in unversionierten Verzeichnissen (`_gutachten/`, `_data/gesetze/`, `config.local.json`).

### Verantwortliche Schwachstellenmeldung

Bitte melde Sicherheitslücken verantwortungsvoll:

1. **Veröffentliche niemals Schwachstellendetails in einem öffentlichen GitHub-Issue.**
2. **GitHub Private Vulnerability Reporting (bevorzugt):** Nutze [Schwachstelle melden](https://github.com/open201miles/rechtsabteilung/security/advisories/new) in diesem Repository für eine vertrauliche Meldung.
3. **Ausweichweg, falls der obige Link kein Meldeformular anzeigt** (private Schwachstellenmeldung für dieses Repository noch nicht aktiviert): eröffne eine [detailfreie Sicherheitskontakt-Anfrage](https://github.com/open201miles/rechtsabteilung/issues/new?title=Security%20contact%20request), die **ausschließlich** die Worte `"Security contact request"` enthält — keinerlei Schwachstellendetails, Exploit-Schritte, Logs, Pfade oder Falldaten. Ein Maintainer vereinbart anschließend einen vertraulichen Rückkanal.
4. Derzeit gibt es kein überwachtes Sicherheits-E-Mail-Postfach; bitte nicht per E-Mail melden und niemals sensible Sachverhalte in öffentlichen Issues posten.

**Reaktionsziele:** Die Maintainer streben eine Empfangsbestätigung innerhalb von **48 Stunden** und eine qualifizierte Ersteinschätzung innerhalb von **5 Werktagen** an (unverbindliche Arbeitsziele, keine vertragliche SLA-Zusage).
