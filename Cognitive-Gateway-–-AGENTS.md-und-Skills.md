**Befund vom 22. Dezember 2026** · [Cognitive Gateway @ec8d6318](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/tree/ec8d6318477a20b74adfef9a46c43112d8c7b03f) · [ai-capabilities @791182df](https://github.com/MatthiasBurger-Coder/ai-capabilities/tree/791182dfd3370782dfdc951f400b82728109266d)

## 1. Was zuerst geändert werden sollte

Cognitive Gateway (CG) braucht einen klaren Einstieg für die **normale Entwicklungsarbeit**. Die Root-Datei regelt geschützte Inspektionen und dateibezogene Verifikation. Die zweite Governance-Datei legt den aktiven Modus fest. Für beide zusammen fehlt eine ausdrückliche Zuordnung zum Lifecycle von ai-capabilities. Die fünf gefundenen lokalen Skills decken bereits wichtige Teilaufgaben ab.

**Erste Änderung:** Den normalen Entwicklungsweg in der Root-Datei verankern, ein versioniertes Projektprofil anlegen und die vorhandenen Reviews und Prüfungen daraus aufrufen. Dafür ist zunächst keine Änderung an der Rust-Prozessengine erforderlich.

Grundlage ist eine statische Prüfung der verlinkten Git-Stände und der offenen Issues. Die Empfehlungen beschreiben den Sollzustand. Installierte Clients, lokale Datenbank, Hooks, CI-Ergebnisse und Branch-Schutz wurden nicht live geprüft.

### Ist-Analyse und Reifegrad

**Gesamteinschätzung vom 22. Dezember 2026 · 6/10.** Die einzelnen Skills beschreiben Diagnose, Lösungsfindung und Prüfung bereits detailliert. Für gewöhnliche Entwicklungsaufgaben bleibt offen, wer den passenden Skill auswählt, welche Nachweise zur aktuellen Revision gehören und wer den nächsten Schritt freigibt.

Die Werte sind eine qualitative Einschätzung der dokumentierten Entwicklungsprozesse. Sie messen weder die Produktreife noch die Erfolgsquote laufender Systeme. Für diese Analyse wurden keine Skills, CI-Jobs oder lokalen Datenbankprüfungen ausgeführt.

| Bereich | Reifegrad | Maßgeblicher Befund |
|---|---:|---|
| Root Cause Analysis | 9/10 | Getrennte Hypothesenbildung und Gegenprüfung, begrenzte Untersuchung und definierte Übergaben |
| Lösungsfindung | 8/10 | Die Reparaturentscheidung setzt eine bestätigte Ursache voraus. |
| Three Amigos | 8/10 | Drei Perspektiven prüfen Anforderungen und Abnahme unabhängig. |
| Hardening | 8/10 | Arbeitsklassen H1–H5, Zulassung und Stoppregeln sind beschrieben. |
| GitHub Issue Management | 8/10 | Der Skill prüft native Eltern-Kind-Beziehungen. |
| Teststeuerung | 7/10 | Die Testauswahl ist geregelt. Die Angaben zu PostgreSQL widersprechen sich. |
| Agenten-Orchestrierung | 4/10 | Die Root-Datei verweist für gewöhnliche Aufgaben nicht ausdrücklich auf die gemeinsame Governance. |
| Workflow-Automatisierung | 4/10 | Über den gesamten Weg vom Kriterium bis zur Worktree-Bereinigung fehlen verbindliche Übergaben. |
| Five Amigos | 2/10 | Eine wesentliche Vertragsänderung löst lokal noch keine verbindliche erweiterte Prüfung aus. |
| Automatisches Erfahrungslernen | 2/10 | Die Wiederverwendung einer validierten Erfahrung in einer zweiten realen Aufgabe ist hier nicht belegt. |

**Prioritäten der Analyse**

- **P0** – Den Einstieg für `DEVELOPMENT` festlegen, beide Governance-Dateien verbinden, Three und Five Amigos gezielt auswählen und CG bereits im Pilotbetrieb konsultieren.
- **P1** – Anforderungen mit revisionsbezogenen Nachweisen verknüpfen, Git- und Worktree-Abschluss regeln und die Datenbankvoraussetzungen für einzelne Tests und vollständige Prüfläufe unterscheiden.
- **P2** – Sprache und Aufbau der Skill-Beschreibungen bei der Dokumentationsprüfung vereinheitlichen.

## 2. Zuständigkeiten und Konflikte

| Geprüfte Quelle | Befund | Änderung |
|---|---|---|
| [AGENTS.md](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/AGENTS.md) und [Hook-Vertrag](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/docs/codex-gateway-hook.md) | Explizite Gateway-Aufträge wie `CG:` erfordern einen erfolgreichen Hook im aktuellen Turn. Sie erlauben ausschließlich die freigegebene Inspektion. | Diese Prüfung hat Vorrang. Kein Workflow-Start, Toolaufruf, Schreiben, Delegieren oder Wechsel in die gewöhnliche Entwicklung innerhalb dieses Turns. |
| [.agents/AGENTS.md](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.agents/AGENTS.md) | Aktuell gelten `DEVELOPMENT`, `FULL_PATH`, `feature_freeze: false` und Git als Autorität. Die Root-Datei verweist für normale Arbeit nicht ausdrücklich auf diese Regeln. | Gemeinsame Regeln von den H1–H5-Regeln für Hardening trennen. Im Root-Einstieg auf die gemeinsame Quelle verweisen. Den Modus einmal auflösen und im Arbeitsnachweis festhalten. |
| [Hardening-Workflow](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.agents/skills/hardening-workflow/SKILL.md) | Verlangt ausdrücklich `HARDENING` mit Zielbindung und Zulassungsprüfung. | Nur im passenden Modus ausführen. `FULL_PATH` allein aktiviert kein Hardening. Einen Widerspruch bei Modus oder Freeze vor Umsetzung klären. |
| [TSW-Prozessinventar](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/docs/tiny-swarm-world-process-inventory.md) | Beschreibt die Übertragbarkeit von TSW-Prozessen. Daraus entsteht kein installierter CG-Befehl. | Keine TSW-Kommandos, Testrechner oder Branch-Regeln ungeprüft übernehmen. Die CG-Einstiegspunkte und Befugnisse im Projektprofil belegen. |
| [Kataloggrenzen](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/docs/catalog-boundaries.md) und [implementation-lifecycle.feature](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/catalog/processes/implementation-lifecycle.feature) | Der generische Prozess v1 kennt unter anderem `THREE_AMIGOS`, `ARCHITECTURE_REVIEW`, `E2E`, `EVIDENCE` und `COMPLETE`. | Entwicklungsskills unter `.agents/skills` halten. Der eingebaute JSON-Katalog unter `catalog/skills` bleibt projektunabhängig. Keine lokalen Markdown-Skills dorthin kopieren. |

**Wichtig für die Architektur:** Bei der Arbeit am Gateway ist CG das Entwicklungsprojekt. Wenn das Gateway selbst Prozesse für andere Projekte ausführt, ist CG das Produkt. Eine Änderung am Entwicklungsablauf ändert den ausgelieferten Prozessvertrag nicht. Soll die Runtime später die neue Review-Auswahl ausführen, braucht sie eine eigene versionierte Änderung mit Kompatibilitäts- und Übergangstests. Ein Five-Amigos-Bericht setzt ein vorgeschriebenes `THREE_AMIGOS`-Gate nicht automatisch auf bestanden.

## 3. Konkreter Vorschlag für AGENTS.md

Den bestehenden Inspektionsabschnitt unverändert voranstellen. Für den normalen Pfad folgenden englischen Abschnitt ergänzen, sobald das vorgeschlagene Projektprofil vorliegt. Die vorhandenen Verifier-Anweisungen bleiben erhalten.

```markdown
## Ordinary development lifecycle

For ordinary development, read the shared governance in .agents/AGENTS.md
and the adopted policy in docs/engineering/project-lifecycle.md.
Record the active mode, task scope, candidate revision and authority.
Use the pinned ai-capabilities lifecycle and its review selection.
Apply hardening-workflow only in HARDENING mode after admission.
Reuse current review findings when scope, revision and independence match.
Plan verification with scripts/codex_verify.py as described below.
Keep prior observations separate from current results.
Record missing required evidence and block the affected transition.
Check authorization separately for publication, merge, issue closure
and cleanup. Preserve the handoff outside disposable worktrees.
```

Der Pfad `docs/engineering/project-lifecycle.md` ist ein Vorschlag. Das [Projektprofil](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/791182dfd3370782dfdc951f400b82728109266d/workflows/ai-assisted-software-lifecycle/templates/project-policy-template.md) einmal für CG ausfüllen. Darin die geprüfte ai-capabilities-Revision, lokale Verantwortliche, Pflichten je Änderung, Freigaben, Rückfallweg und Aktualisierung festhalten. Die oben verlinkte Revision ist der Prüfstand. Ihre Übernahme muss im CG-Review entschieden werden.

Pro Aufgabe den [Arbeitsnachweis](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/791182dfd3370782dfdc951f400b82728109266d/workflows/ai-assisted-software-lifecycle/templates/work-record-template.md) verwenden. Ein Eintrag verbindet Issue, Anforderung, Akzeptanzbeispiel, Revision, Entscheidung, Prüfbefehl, Ergebnis, Nachweis und nächsten Verantwortlichen. Bei vorhandenen Einträgen auf sie verweisen. Keine zweite Sammlung identischer Nachweise anlegen.

## 4. Die fünf lokalen Skills

| Skill | Beibehalten | Gezielt ergänzen |
|---|---|---|
| [three-amigos-requirement-gatekeeper](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.agents/skills/three-amigos-requirement-gatekeeper/SKILL.md) | Fachliche Sicht, Architektur/Entwicklung, QA, Gegenprüfung und Abschlussmatrix | Für begrenzte Fragen R5 anwenden. Vorhandene Befunde je Kriterium zuordnen. Fehlende Beiträge und Einzelagenten-Durchläufe sichtbar kennzeichnen. |
| [root-cause-analysis](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.agents/skills/root-cause-analysis/SKILL.md) | Lesende Diagnose und Evidenzregister | Ursache, Sicherheit der Aussage, betroffene Revision und offene Risiken an R3 übergeben. Keine Reparatur aus dem Diagnoseauftrag ableiten. |
| [rca-three-amigos-resolution](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.agents/skills/rca-three-amigos-resolution/SKILL.md) | Unabhängige Lösungssuche nach bestätigter Ursache | Gate 2 bis zu drei unabhängigen Beiträgen offen halten. Bei festgefahrenem Konflikt oder systematischer Wiederholung nur die offene Frage über R2 eskalieren. |
| [hardening-workflow](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.agents/skills/hardening-workflow/SKILL.md) | Ziel- und Umfangsbindung, Admission, Regression, echte E2E-Prüfung und Evidence Audit | Modus aus einer Quelle lesen. Entscheidung und Belege in denselben Arbeitsnachweis zurückgeben. |
| [github-sub-issues](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.agents/skills/github-sub-issues/SKILL.md) | Bestehende Issues suchen, native Elternbeziehung herstellen und prüfen | Bei autorisierter Zerlegung die Übergabe aus [Agile Work Management](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/791182dfd3370782dfdc951f400b82728109266d/workflows/agile-work-management/WORKFLOW.md) verwenden. Reihenfolge und echte Blocker getrennt dokumentieren. |

**Neue Skills:** Für den ersten Pilot reicht die Verknüpfung über Root-Datei und Projektprofil. Falls Pi und Codex für dieselbe Auswahl eigene Logik benötigen, einen gemeinsamen dünnen Einstieg wie `development-lifecycle` ergänzen. Fünf neue Rollendateien oder eine zweite RCA-Kette würden Regeln duplizieren.

### Die fünf Rollen der Ursachenanalyse

| Rolle | Aufgabe |
|---|---|
| `triage-scoper` | Soll- und Ist-Verhalten, Zeitfenster und Untersuchungsumfang bestimmen |
| `evidence-collector` | Belege aus Code, Git, Laufzeit, Konfiguration und Abhängigkeiten sammeln |
| `hypothesis-generator` | Konkurrierende Ursachen mit überprüfbaren Vorhersagen formulieren |
| `adversarial-verifier` | Unabhängig nach Gegenbelegen suchen, ohne die Rangfolge des Generators zu kennen |
| `report-synthesizer` | Bestätigte Befunde, Lücken und offene Prüfungen im Bericht zusammenführen |

Die RCA erlaubt höchstens zwei Prüfrunden. Bleibt die Ursache unklar, endet der Lauf mit `inconclusive`. Die fünf Rollen untersuchen eine Ursache. Das Five-Amigos-Review bewertet dagegen wesentliche Änderungsentscheidungen.

## 5. Wann Three Amigos und wann Five Amigos?

Die [Review-Auswahl R1–R6](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/791182dfd3370782dfdc951f400b82728109266d/workflows/ai-assisted-software-lifecycle/WORKFLOW.md#review-selection) gilt für die konkrete Frage. R1 prüft bei jedem Einstieg und jeder Rückkehr Pflichtprüfungen, Befugnisse und offene Vetos. R2 hat bei bestehenden Konflikten Vorrang. R6 führt die Befunde zum zuständigen Entscheidungsträger zurück.

```mermaid
flowchart TD
    A[Anfrage] --> B{Explizite CG-Inspektion?}
    B -->|Ja| C[Hook prüfen und Inspektion abschließen oder stoppen]
    B -->|Nein| D[Modus und Befugnisse prüfen]
    D --> E{Welche Frage ist offen?}
    E -->|R2 Konflikt| F[Verantwortlichen einbeziehen]
    E -->|R3 Vorfall| G[RCA und lokale Lösungsprüfung]
    E -->|R4 Wesentliche Änderung| H[Five Amigos]
    E -->|R5 Begrenzte Änderung| I[Befunde nutzen oder Three Amigos]
    F -->|Eskalation zulässig| H
    G --> J[R6 Ergebnisse und Vetos prüfen]
    H --> J
    I --> J
    J --> K{Übergang freigegeben?}
    K -->|Ja| L[Nächster autorisierter Schritt]
    K -->|Nein| M[Lücke und Verantwortlichen festhalten]
```

- **R3:** Bei einem fehlgeschlagenen Datenbanktest zuerst die Ursache klären. Ist sie unbestätigt, bleibt die Diagnose offen.
- **R4:** Eine geänderte MCP-Schnittstelle für Pi und Codex oder eine neue Freigabelogik für Lerndaten betrifft mehrere Beteiligte. [Five Amigos](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/791182dfd3370782dfdc951f400b82728109266d/workflows/five-amigos-round-table/WORKFLOW.md) trennt Requirements Engineering, Test, Senior Development, Architektur und Key User. Eine simulierte Nutzersicht bleibt eine Hypothese.
- **R5:** Bei einem eingegrenzten Fehler in einer bestehenden Zuordnung reichen passende Befunde oder eine gezielte lokale Prüfung. Keine zweite vollständige Review-Runde für dieselbe Frage.

## 6. Verifikation vom Kriterium bis zur Auslieferung

Die [Requirements-to-Evidence-Matrix](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/791182dfd3370782dfdc951f400b82728109266d/workflows/requirements-to-evidence/WORKFLOW.md) mit dem vorhandenen [Verifier](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/scripts/codex_verify.py) und der CI verbinden.

| Zeitpunkt | Konkreter Schritt | Aussagegrenze |
|---|---|---|
| Vor dem Editieren | `python3 scripts/codex_verify.py plan-file PATH` mit relativem Pfad. Frühere Fehler und `review_files` auf tatsächlichen Zusammenhang prüfen. | Historie hilft bei der Auswahl. Sie liefert kein aktuelles Prüfergebnis. |
| Gezielte Prüfung | Bei genau einer geeigneten beobachteten Zuordnung `python3 scripts/codex_verify.py run-file PATH`. Sonst explizit `run PACKAGE SUITE` oder `run python:GROUP test_NAME` über denselben Verifier. | Bei fehlender Planung autorisierte native Prüfungen fortsetzen. Unklare Ausführung vor Wiederholung klären. |
| Format und vollständiges Gate | [Format-Workflow](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.github/workflows/format.yml), `cargo fmt --all --check` und bei erforderlicher Gesamtprüfung `python3 tests/scripts/quality-gate.py`. | Die [Gate-Dokumentation](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/docs/declarative-quality-gates.md#run-the-complete-gate) fordert PostgreSQL und erklärt kurz darauf eine Datenbank für entbehrlich. Diese Aussage auf tatsächlich datenbankfreie Tests begrenzen. |
| CI und Integration | [Rust Quality](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/blob/ec8d6318477a20b74adfef9a46c43112d8c7b03f/.github/workflows/rust.yml) führt die vier Teile `foundation`, `application`, `models` und `connectors` zusammen. PostgreSQL, Migrationen und TLS sind im Workflow berücksichtigt. | Alle erforderlichen Teile und das Gesamtergebnis mit der tatsächlich geprüften Revision verbinden. Einzelne grüne Jobs belegen kein vollständiges Gate. |
| Übergabe | [Git Delivery](https://github.com/MatthiasBurger-Coder/ai-capabilities/blob/791182dfd3370782dfdc951f400b82728109266d/workflows/git-delivery/WORKFLOW.md) auf aktuelle PR-Revision, Basis, Reviews, Pflichtchecks und Befugnisse anwenden. | Bei geändertem Head Nachweise neu bewerten. Merge bestätigen, Issue-Abschluss und Bereinigung einzeln prüfen. Eine Lernentscheidung löst keinen Merge aus. |

Die TSW-Testmatrix für Windows und natives Linux gehört zum TSW-Produkt. Für CG leiten sich die erforderlichen Umgebungen aus dem geänderten Vertrag ab. Bei Änderungen an Clients oder Hooks muss der betroffene installierte Einstieg nachgewiesen werden. Ein erfolgreicher Rust-Test allein belegt keine Pi- oder Codex-Nutzung.

## 7. EPIC-15 direkt nutzen

[EPIC-15 #475](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/475) besitzt bereits die Aufgaben für die Nutzung von CG bei der eigenen Entwicklung. Der folgende Ablauf ist ein Umsetzungsplan. Der Status der Issues allein belegt keinen laufenden Lernkreislauf.

| Arbeit | Vorhandene Zuständigkeit |
|---|---|
| Sofort parallel beginnen | [#476](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/476) prüft den aktiven Datenspeicher. [#477](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/477) prüft den lesenden Pilot mit Pi und Codex über `cg_situation_inspect_v1`. Den zurückgegebenen Stand separat gegen Git verifizieren. |
| Kontext vor der Bearbeitung | [#478](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/478) aktualisiert Projektdaten. [#479](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/479) bindet den Abruf nach #477 vor der ersten Änderung ein. Vorhandene Admission-Daten ermöglichen den Einstieg. |
| Erfahrung erfassen | [#480](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/480) verbindet Änderung und Prüfnachweis. [#481](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/481) erfasst ein geeignetes Ergebnis genau einmal als ausstehend. [#482](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/482) validiert, verwirft oder widerruft es. |
| Wiederverwendung und Betrieb | [#483](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/483) nutzt eine validierte Erfahrung. [#484](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/484) aktualisiert externe Nachweise. [#485](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/485) macht Status und Wiederaufnahme nachvollziehbar. |
| Endabnahme | [#486](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/486) verlangt zwei echte Aufgaben mit separaten PRs, nachvollziehbarer Beteiligung beider Clients und Wiederverwendung nach Neustart. |

**Beispiel für die entscheidende Grenze:** Bei einer gewöhnlichen Entwicklungsaufgabe ist der beratende Abruf nicht erreichbar. Den Ausfall protokollieren, die bereits erlaubte Arbeit ohne CG-Unterstützung fortsetzen und keine erfolgreiche Assistenz behaupten. Bei einer expliziten `CG:`-Inspektion ohne gültigen Hook endet der Vorgang hingegen sofort. Fehlende Pflichtprüfungen bleiben in beiden Fällen offen.

### Zielbild für die Aufgabensteuerung

`ai-capabilities` definiert die gemeinsamen Entscheidungsregeln. Die CG-Governance wählt den Weg und die lokalen Skills setzen ihn um. GitHub hält Revisionen, Reviews und Liefernachweise fest. Die CG-Laufzeit stellt Kontext und validierte Erfahrungen bereit. Der folgende Ablauf beschreibt die geplante Integration.

```mermaid
flowchart TD
    A["Auftrag in AGENTS.md einordnen"] --> B{"Welcher Modus gilt?"}
    B -->|Explizite Inspektion| C["Aktuellen Hook prüfen"]
    C --> D["Nur freigegebenen Befund liefern oder stoppen"]
    B -->|Hardening| E["Ziel, Arbeitsklasse und Zulassung prüfen"]
    E -->|Zugelassen| F["CG konsultieren oder Ausfall festhalten"]
    B -->|Development| F
    F --> G{"Welche Frage ist offen?"}
    G -->|Begrenzt| H["Three Amigos"]
    G -->|Wesentliche Änderung| I["Five Amigos"]
    G -->|Fehlerursache| J["RCA"]
    J -->|Bestätigt| K["Reparatur unabhängig bewerten"]
    J -->|Ungeklärt| L["Lücken dokumentieren und Reparatur zurückstellen"]
    H --> M["Freigabe und Umfang prüfen"]
    I --> M
    K --> M
    M -->|Freigegeben| N["Branch und Worktree einrichten"]
    N --> O["Umsetzen und aktuelle Revision prüfen"]
    O -->|Fehler| P["Freigabe anhalten und Fehler eingrenzen"]
    O -->|Nachweise vollständig| Q["PR und Review durchführen"]
    Q --> R["Merge, Issue-Abschluss und Bereinigung einzeln prüfen"]
    R --> S["Geeignete Ergebnisse erfassen und validieren"]
    S --> T["Nutzen in der nächsten Aufgabe belegen"]
```

## 8. Empfohlene Bearbeitungsreihenfolge

1. **Governance-PR:** Root-Verweis, Modustrennung und versioniertes Projektprofil gemeinsam ändern. Die bisherige Inspektionsgrenze mit Positiv- und Negativfällen absichern.
2. **Pilot parallel dazu:** #476 und #477 nutzen. Einen echten Fall mit Arbeitsnachweis beginnen, ohne auf den gesamten Ausbau von EPIC-15 zu warten.
3. **Review und Nachweise:** Die fünf vorhandenen Skills an R1–R6 anbinden. Für jede Pflichtentscheidung Verantwortliche, Revision, Prüfergebnis und offene Einwände erfassen. Den PostgreSQL-Widerspruch korrigieren.
4. **Übergabe und Lernen:** Git Delivery separat autorisieren. Den bestehenden EPIC-15-Pfad bis #486 nachweisen. Erst danach über zusätzliche Automatisierung entscheiden.

### Umsetzung in EPIC-16

Alle zehn Sub-Issues von [EPIC-16 #501](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/501) waren zum Analysezeitpunkt offen. Die letzte Spalte nennt die direkten Voraussetzungen für den Start. Für die Abnahme gelten zusätzlich die unten beschriebenen Praxisnachweise.

| Reihenfolge | Issue | Ergebnis | Voraussetzung |
|---:|---|---|---|
| 1 | [#502](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/502) | Lifecycle-Version und CG-Projektregeln festlegen | Start |
| 2 | [#503](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/503) | Inspektion, Entwicklung und Hardening trennen | #502 |
| 3 | [#504](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/504) | Three und Five Amigos auswählen | #503 |
| 4 | [#505](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/505) | RCA und Reparaturentscheidung getrennt übergeben | #504 |
| 5 | [#506](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/506) | Anforderungen bis zur Abnahme verfolgen | #504 |
| 6 | [#507](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/507) | Verifikation, PostgreSQL und CI abgleichen | #506 |
| 7 | [#508](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/508) | Nachweise aus EPIC-15 referenzieren | #503, #506 |
| 8 | [#509](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/509) | Git-Auslieferung und native Issue-Verwaltung absichern | #506, #507 |
| 9 | [#510](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/510) | Dokumentation und Skill-Verweise prüfen | #505, #507, #508, #509 |
| 10 | [#511](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/511) | Workflow an realer CG-Arbeit abnehmen | #510 |

**Parallel starten** lassen sich die Projektregeln [#502](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/502), die Prüfung der Entwicklungsdatenbank [#476](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/476) und der Pi-/Codex-Pilot [#477](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/477). Die Einführung selbst liefert damit den ersten Anwendungsfall für CG. Für [#511](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/511) zählen nachvollziehbare Pilotbelege aus [#477](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/477) oder gleichwertige akzeptierte Nachweise aus [#486](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/486). Die Abnahme des Lernens über zwei Aufgaben bleibt bei [EPIC-15](https://github.com/MatthiasBurger-Coder/Cognitive-Gateway/issues/475).

### Abnahmekriterien für die Einführung

- Eine abgelehnte explizite Inspektion führt zu keinem Toolaufruf. Ein Ausfall der beratenden Planung blockiert keine anderweitig autorisierte normale Arbeit.
- Eine gewöhnliche Änderung aktiviert kein Hardening. Im Hardening-Modus kann eine fehlende Zulassungsentscheidung nicht übersprungen werden.
- Ein begrenzter Fall und eine wesentliche Vertragsänderung zeigen nachvollziehbar unterschiedliche Review-Wege. Fehlende unabhängige Beiträge bleiben offen.
- Ein früherer Erfolg, eine abweichende Revision oder eine ausstehende Lernerfahrung kann keine aktuelle Freigabe erteilen.
- Aufgabe B weist nach, welche validierte Erfahrung aus Aufgabe A eine konkrete Entscheidung beeinflusst hat. Auch ein fehlender Nutzen wird dokumentiert.