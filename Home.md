**Projektanalysen** · Tiny Swarm World (unten) · [Cognitive Gateway – AGENTS.md und Skills](https://github.com/MatthiasBurger-Coder/ai-capabilities/wiki/Cognitive-Gateway-%E2%80%93-AGENTS.md-und-Skills)

# Tiny Swarm World – Skills, AGENTS.md und plattformübergreifende Tests

**Konzept vom 22. Dezember 2026** · [EPIC #597](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/597) · [Einstieg mit AC-01](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/598)

Die bestehende Skill-Landschaft von TSW lässt sich weiterverwenden. Wir müssen die Prozesssteuerung vereinheitlichen und die Testausführung von der Entwicklungsumgebung entkoppeln. Die größte Lücke ist die gemeinsame Steuerung der Tests auf den beiden vorgesehenen Rechnern.

Diese Seite beschreibt den Ausgangsstand und den vorgeschlagenen Umbau. Maßgeblich für die Ausführung bleiben die freigegebenen Regeln im Repository. Den Umsetzungsstand zeigen die verknüpften Issues.

## 1. Ist-Analyse

| Bereich | Befund | Handlungsbedarf |
|---|---|---|
| Hexagonale Python-Architektur | Verbindlich definiert | Beibehalten |
| Skill Registry, Owner Map und Workflow Executor | Vorhanden | Zuständigkeiten abgleichen |
| Git Worktrees und `push auto` | Im Prozess vorgesehen | Abschluss und Wiederaufnahme präzisieren |
| Three Amigos | In mehreren Skills verankert | Review-Auswahl mit Five Amigos abstimmen |
| Requirements-to-Evidence | Teilweise vorhanden | Anforderungen bis zum Testnachweis verknüpfen |
| Linux-Testrechner | Identitätsprüfung vorhanden | Weiterverwenden |
| Windows-Testrechner | Keine gleichwertige zentrale Steuerung | Ziel und Identität prüfen |
| Windows CI | Pester-Vertragstests vorhanden | Echte Installation getrennt prüfen |
| Plattformübergreifende Teststeuerung | Gemeinsame Entscheidung fehlt | Ergebnisse je Revision zusammenführen |

## 2. Die konkreten Widersprüche

### AGENTS.md und Windows-Tests

Die [AGENTS.md](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/AGENTS.md) verlangt für autorisierte Agententests den vorgesehenen nativen Linux-Testrechner. Linux-Python, POSIX-Kommandos und die bisherige Linux-only-Dokumentation müssen auf den passenden Kontext begrenzt werden. Natives Linux bleibt die Referenzumgebung.

### Quality-Gate-Skill und Ausführungskontext

Der [Skill quality-gate](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/.agents/skills/quality-gate/SKILL.md) verweist unter Windows auf WSL. Wir brauchen drei unterscheidbare Kontexte auf zwei Testrechnern.

| Kontext | Aufgabe |
|---|---|
| Natives Linux | Referenzimplementierung und Linux-Installation |
| Natives Windows | PowerShell, Windows-Konfiguration und WSL-Bootstrap |
| WSL2 Ubuntu auf dem Windows-Rechner | Linux-Gastsystem, Integration und Servicebetrieb |

Ein erfolgreicher WSL2-Test belegt weder die native Linux-Installation noch das Verhalten von Windows PowerShell.

### Unterschiedliche Testzeitpunkte

| Quelle | Bisherige Vorgabe |
|---|---|
| `AGENTS.md` | Tests bei PR-Erstellung oder ausdrücklicher Anforderung |
| `quality-gate-orchestrator` | Pflichtprüfungen vor Commit und Push |
| `workflow-execute.md` | Blockierende Qualitätsentscheidung D8 |
| `commit_push.md` | Quality Gate vor Commit |

Vorschlag für [AC-04](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/601) – Für jeden Übergang festlegen, welche Prüfungen bereits autorisiert und fällig sind. Vor dem Commit gelten die lokalen D8-Prüfungen. Nach dem Commit steht die eindeutige Revision für die Testrechner bereit. Zur Merge-Entscheidung müssen alle erforderlichen Nachweise einschließlich CI, Reviews und gegebenenfalls Sonar vorliegen. Q11 bleibt standardmäßig ein nachgelagerter Bericht.

### Grenzen von GitHub Actions

Der [bestehende Workflow](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/blob/main/.github/workflows/python-quality-gate.yml) führt das Python Quality Gate auf `ubuntu-latest` und Pester auf `windows-latest` aus. Der Windows-Job heißt ausdrücklich „WSL planner contracts (no live guest)“. Eine vollständige Installation auf dem vorgesehenen Windows-Rechner bleibt separat nachzuweisen.

## 3. Zielarchitektur

Ein zentraler Workflow verteilt die Prüfungen. Der Entwicklungsrechner kann Windows oder Linux verwenden. Die geänderte Funktion und ihre Akzeptanzkriterien bestimmen die Testziele.

```mermaid
flowchart TD
    A[Codex / Pi] --> B[TSW Lead Architect]
    B --> C[AI Capabilities Lifecycle]
    C --> D[Review-Auswahl und Five Amigos]
    D --> E[Requirements to Evidence]
    E --> F[Workflow Executor]
    F --> G[Quality Gate Orchestrator]
    G --> H[Test Environment Router]
    H --> I[Linux-Testrechner]
    H --> J[Windows-Testrechner]
    H --> K[GitHub Actions]
    I --> L[Python Quality Gate]
    I --> M[Native Linux Integration]
    J --> N[PowerShell und Pester]
    J --> O[WSL2 Ubuntu Integration]
    L --> P[Nachweise zusammenführen]
    M --> P
    N --> P
    O --> P
    K --> P
    P --> Q{Alle Pflichtprüfungen bestanden?}
    Q -->|Nein| R[Ursache prüfen und beheben]
    R --> F
    Q -->|Ja| S[Git Delivery]
    S --> T[PR-Prüfungen und Merge bestätigen]
    T --> U[Issue-Abschluss und Cleanup]
```

## 4. AGENTS.md umbauen

Die Root-Datei soll die Ausführung steuern und für Detailregeln auf die jeweils zuständige Quelle verweisen.

| Abschnitt | Inhalt |
|---|---|
| Project Identity | TSW, Python, Docker Swarm, Incus |
| Architecture Constraints | Hexagonale Architektur |
| Lifecycle Governance | Versionierter Bezug zu ai-capabilities |
| Review Selection | Five Amigos und bestehende Reviews |
| Execution Environments | Linux, Windows und WSL2 |
| Verification Policy | Testmatrix und Nachweispflichten |
| Safety Boundaries | Infrastrukturänderungen und Freigaben |
| Git Delivery | Branch, Worktree, PR, Merge und Cleanup |
| Skill Routing | Verweise auf zuständige Skills |

Allgemeine Prozesse kommen aus einer festgelegten, geprüften Revision von ai-capabilities. Technische Besonderheiten und ausführbare Werkzeuge bleiben in TSW.

## 5. Zentrale Konfiguration der Testrechner

Vorgeschlagene Datei `.agents/config/test-environments.yaml`. Dieses Beispiel beschreibt das Zielbild. Die Ausführungslogik und die konkrete Windows-Verbindung sind noch zu qualifizieren.

```yaml
version: 1
environments:
  native-linux:
    platform: linux
    runtime: native
    connection: ssh
    host_ref: TSW_LINUX_TEST_HOST
    identity_verification: required
    capabilities:
      - python
      - quality-gate
      - incus
      - docker-swarm
      - native-installation

  native-windows:
    platform: windows
    runtime: native
    connection: powershell-remoting
    host_ref: TSW_WINDOWS_TEST_HOST
    identity_verification: required
    capabilities:
      - powershell
      - pester
      - windows-bootstrap
      - wsl-provisioning

  wsl-ubuntu:
    platform: linux
    runtime: wsl2
    parent: native-windows
    distribution_ref: TSW_WSL_DISTRIBUTION
    capabilities:
      - linux-integration
      - docker-swarm
      - service-access
      - windows-bridge

verification:
  same_commit_required: true
  clean_checkout_required: true
  evidence_required: true
  live_consent_required: true
```

Rechnernamen, IP-Adressen, Zugangsdaten und Identitätsmerkmale bleiben außerhalb des Repositorys. Die bestehende Linux-Identitätsprüfung bleibt erhalten. Windows erhält eine gleichwertige Prüfung. Der Gast muss zur freigegebenen Distribution auf dem identifizierten Windows-Rechner gehören. Die Auswahl eines Rechners erteilt keine Freigabe für Infrastrukturänderungen.

## 6. Automatische Testmatrix

| Änderung | Natives Linux | Windows | WSL2 |
|---|---|---|---|
| `tsw_core` | Pflicht | Pflicht | Pflicht |
| `tsw_native_linux` ohne gemeinsame Auswirkung | Pflicht | entfällt mit Begründung | entfällt mit Begründung |
| `tsw_windows_wsl` | Regression | Pflicht | Pflicht |
| `setup_wsl.ps1` | Regression | Pflicht | Pflicht |
| Gemeinsamer Installer | Pflicht | Pflicht | Pflicht |
| Netzwerk oder DNS mit gemeinsamer Wirkung | Pflicht | Pflicht | Pflicht |
| Gemeinsame Service-Konfiguration | Pflicht | Pflicht | Pflicht |
| Dokumentation | nach Inhalt | nach Inhalt | nach Inhalt |
| Plattformübergreifender Release Candidate | Pflicht | Pflicht | Pflicht |

Die Matrix legt fest, welche Kontexte abgedeckt werden müssen. Der Workflow entscheidet anhand der Akzeptanzkriterien, ob Vertragstests ausreichen oder eine Live-Installation erforderlich ist. Bei unklarer Auswirkung wird die Auswahl geprüft. Eine fehlende Freigabe für einen erforderlichen Live-Test bleibt sichtbar und blockiert die betroffene Entscheidung.

## 7. Welche Skills ändern sich?

| Bestehender Skill | Änderung |
|---|---|
| `workflow-authoring` | Testumgebungen und Nachweise bereits bei der Erstellung einplanen |
| `workflow-executor` | Verteilte Tests ausführen und wiederaufnehmen |
| `workflow-orchestration` | Plattformübergreifende Arbeit koordinieren |
| `execution-profile-router` | Technische Ausführungsprofile auswählen |
| `quality-impact-classifier` | Plattformabhängigkeiten bestimmen |
| `quality-gate` | Windows-, Linux- und WSL-Kontexte unterscheiden |
| `quality-gate-orchestrator` | Ergebnisse aller Testrechner zusammenführen |
| `platform-quality-gates` | Plattformspezifische Prüfregeln anwenden |
| `platform-verification` | Rechneridentität und Voraussetzungen prüfen |
| `issue-completion-auditor` | Vollständigkeit sämtlicher Nachweise prüfen |
| `release-branch-governance` | Git Delivery integrieren |
| `git-clean` | Branches und Worktrees kontrolliert bereinigen |

Drei zusätzliche Fähigkeiten werden benötigt. Erst die Bestandsaufnahme entscheidet, ob eigene Skills sinnvoll sind.

| Möglicher Skill | Aufgabe |
|---|---|
| `test-environment-router` | Testrechner auswählen und Erreichbarkeit prüfen |
| `distributed-test-executor` | Ausführung auf mehreren Rechnern synchronisieren |
| `cross-platform-evidence-validator` | Ergebnisse prüfen und zusammenführen |

Python-Adapter übernehmen die technische Ausführung über die vorhandenen hexagonalen Schnittstellen. Die Skills steuern den Ablauf.

## 8. Beispiel für [#574 – Installation State and Recovery](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/574)

Der angestrebte Ablauf beginnt mit `workflow create #574`.

1. Issue, Abhängigkeiten und vorhandene Nachweise lesen.
2. Branch-Typ und Konflikte prüfen. Branch und Worktree vor dem Erstellen der Workflow-Datei anlegen.
3. Anforderungen und Akzeptanzkriterien ermitteln.
4. Die plattformübergreifende Änderung durch Five Amigos prüfen lassen.
5. Testmatrix erstellen und Nachweispflichten zuordnen.
6. Den Workflow nach den bestehenden Regeln veröffentlichen. Die Veröffentlichung allein löst keinen Merge aus.

Mit `workflow execute` beginnt die Umsetzung. Nach den fälligen lokalen Prüfungen wird ein unveränderlicher Testkandidat bereitgestellt.

```mermaid
sequenceDiagram
    participant C as Codex
    participant G as Git
    participant L as Linux
    participant W as Windows
    participant E as Nachweise
    C->>G: Testkandidat bereitstellen
    G-->>C: Commit SHA
    par Natives Linux
        C->>L: Exakten Commit bereitstellen
        L->>L: Quality Gate und Regression
        L-->>E: Linux-Ergebnisse
    and Windows und WSL2
        C->>W: Exakten Commit bereitstellen
        W->>W: Pester und WSL2-Prüfungen
        W-->>E: Host und Gast getrennt melden
    end
    E->>E: Revision und Vollständigkeit prüfen
    E-->>C: PASS oder BLOCKED
```

**Alle Testrechner müssen exakt denselben Softwarestand prüfen.** Bei einem neuen Commit muss die neue Revision qualifiziert werden. Nach einem Verbindungsabbruch wird zuerst der tatsächliche Zustand ermittelt. Erst danach darf ein Vorgang erneut ausgeführt werden.

Mit `push auto` werden die freigegebenen Schritte ausgeführt. Vor dem Merge sind der aktuelle PR-Stand, die Basis, Reviews, CI und gegebenenfalls Sonar zu prüfen. Nach bestätigtem Merge folgen der autorisierte Issue-Abschluss und die Bereinigung. Ein sauberer, aufgabeneigener Worktree wird vor seinem lokalen Branch entfernt. Bei unklarem Status bleiben Arbeitsstand und Nachweise erhalten.

## 9. Integration von ai-capabilities

| Workflow | Verwendung in TSW |
|---|---|
| [AI-Assisted Software Lifecycle](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/main/workflows/ai-assisted-software-lifecycle/WORKFLOW.md) | Gesamtsteuerung |
| [Five Amigos](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/main/workflows/five-amigos-round-table/WORKFLOW.md) | Fachliche und technische Entscheidungen |
| [Requirements to Evidence](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/main/workflows/requirements-to-evidence/WORKFLOW.md) | Anforderungen bis zum Testnachweis |
| [Git Delivery](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/main/workflows/git-delivery/WORKFLOW.md) | Veröffentlichung, Merge und Bereinigung |

Five Amigos eignet sich für komplexe, risikobehaftete und plattformübergreifende Änderungen. Bei kleineren Änderungen können bestehende Three-Amigos-Prüfungen weiterverwendet werden, sofern die Review-Auswahl dies zulässt. Ein bereits beantworteter Prüfpunkt wird nur bei neuen Erkenntnissen erneut geöffnet.

## 10. Bestehende EPICs und Zuständigkeiten

| Issue | Abgrenzung |
|---|---|
| [#565](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/565) | WSL hat Priorität. Produktentwicklung parallel fortsetzen. |
| [#587](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/587) und [#588](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/588) | Vorhandene Service-, Recovery-, Dispatch- und Sitzungsfunktionen weiterverwenden. |
| [#567](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/567) | Abgeschlossene Bootstrap- und Architekturarbeit berücksichtigen. |
| [#577](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/577) | Vorhandene Tests aufrufen und Lücken dort melden. [#575](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/575) und [#576](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/576) bleiben Voraussetzungen für die dortige Abnahme. |
| [#579](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/579) | Unabhängige Windows-Abnahme auf einem sauberen Host und einem Host mit vorhandener weiterer Distribution erhalten. |
| [#580](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/580) | Englischen Entwurf für [#579](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/579) bereitstellen. Endgültige Supportentscheidung erst nach der Abnahme. |
| [#550](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/550) | Native Classic-Betriebsreife getrennt nachweisen. |
| [#377](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/377) | Bestehende oder geplante Verträge aus [#382](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/382) bis [#386](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/386) sowie [#388](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/388) und [#389](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/389) für Inventar, Vertrauen, Ausführung und Nachweise berücksichtigen. Keine zweite allgemeine Host-Verwaltung aufbauen. |
| [#319](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/319) und [#251](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/251) | Profilübergreifende Release-Qualifikation und Produktvision bleiben eigenständig. |
| [#554](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/554) | Ansible und Infrastrukturvarianten bleiben unabhängig und zurückgestellt. |

## 11. Empfohlene Umsetzungsreihenfolge

[AI Capabilities Adoption and Cross-Platform Engineering Workflow – EPIC #597](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/597)

Die Nummern geben die empfohlene Reihenfolge vor. Nur die letzte Spalte enthält zwingende Vorgänger. Die beiden nativen Adapter können nach AC-08 parallel in getrennten Worktrees entstehen.

| Reihenfolge | Story | Direkte Voraussetzungen |
|---:|---|---|
| 1 | [#598](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/598) Existing Governance and Skill Conflict Audit | Hier beginnen |
| 2 | [#599](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/599) AI Capabilities Versioned Integration | [#598](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/598) |
| 3 | [#600](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/600) AGENTS.md Governance Consolidation | [#599](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/599) |
| 4 | [#601](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/601) Unified Verification and Quality Policy | [#600](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/600) |
| 5 | [#602](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/602) Test Environment Registry and Host Identity | [#601](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/601) |
| 6 | [#603](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/603) Cross-Platform Test Impact Classification | [#601](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/601), [#602](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/602) |
| 7 | [#604](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/604) Five Amigos Lifecycle Integration | [#603](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/603) |
| 8 | [#605](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/605) Requirements-to-Evidence Integration | [#603](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/603), [#604](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/604) |
| 9 | [#606](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/606) Native Linux Test Execution Adapter | [#602](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/602), [#605](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/605) |
| 10 | [#607](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/607) Native Windows Test Execution Adapter | [#602](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/602), [#605](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/605) |
| 11 | [#608](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/608) WSL2 Guest Test Execution Adapter | [#607](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/607) |
| 12 | [#609](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/609) Distributed Test Execution and Synchronization | [#606](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/606), [#607](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/607), [#608](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/608) |
| 13 | [#610](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/610) Evidence Aggregation and Validation | [#609](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/609) |
| 14 | [#611](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/611) RCA and Failed Verification Recovery | [#610](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/610) |
| 15 | [#612](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/612) Git Delivery and Automated Cleanup | [#610](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/610), [#611](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/611) |
| 16 | [#613](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/613) End-to-End Workflow Qualification | [#612](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/612) |
| 17 | [#614](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/614) Skill Registry and Documentation Reconciliation | [#613](https://github.com/MatthiasBurger-Coder/Tiny-Swarm-World/issues/613) |

## Empfehlung für den Einstieg

Die laufende WSL-Entwicklung kann weitergehen. Zuerst klären wir widersprüchliche Regeln, definieren beide Testrechner und legen die Testmatrix fest. Ab AC-06 kann die geprüfte Matrix zunächst manuell verwendet werden. Die automatisierte Ausführung folgt schrittweise.

Der angestrebte Bedienablauf bleibt kurz.

```text
workflow create #574
workflow execute
push auto
```

Der Workflow koordiniert Testausführung, Ursachenanalyse, Nachweisführung und autorisierte Bereinigung. Diese Aufteilung erleichtert die spätere Anbindung von Cognitive Gateway und Forensic Analytics.