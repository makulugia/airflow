<!-- SPDX-License-Identifier: Apache-2.0
     https://www.apache.org/licenses/LICENSE-2.0 -->

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [German (de) Translation Agent Skill](#german-de-translation-agent-skill)
  - [1. Core Airflow Terminology](#1-core-airflow-terminology)
  - [2. Standard Translations](#2-standard-translations)
  - [3. Tone and Register](#3-tone-and-register)
  - [4. Consistency Rules (DO / DON'T)](#4-consistency-rules-do--dont)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# German (de) Translation Agent Skill

This file contains German language specific guidelines for German translations in the Airflow UI.

---

## 1. Core Airflow Terminology

The following terms **must remain in English unchanged** (case-sensitive):

- `Dag` / `Dags` — Airflow concept; never write "DAG". The term is treated as neutral in German ("das Dag"). The term is intentionally not translated because it is a core concept in Airflow and widely used in documentation and code.
- `Pool` / `Pools` — Untranslated.
- `Provider` / `Providers` — Untranslated.
- `Operator` / `Operatoren` — Technical implementation term; remains "Operator" in singular and "Operatoren" in plural.
- `ID` — Universal abbreviation (capitalized).
- `Triggerer` — Component name in Airflow responsible for handling deferred tasks. The term remains untranslated to stay consistent with the codebase and documentation.
- `Dag Version` — Versioning identifier; both words are already established Airflow terms that remain untranslated.
- Log levels: `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG` — **must remain unchanged**.

### Code & Technical Identifiers (Never Translate)

- Python class names
- Function names
- Variable names
- Configuration keys (e.g., `dag_id`, `task_id`)
- CLI flags
- File paths
- URLs
- Environment variable names

---

## 2. Standard Translations

The following translations **must be used consistently**.

### Core Concepts

| English Term  | German Translation           | Rationale                                                                                                                                                                                                                     |
|---------------|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Asset         | Datenset (Asset)             | Since the term is relatively new in Airflow and no established German terminology exists yet, "Datenset" reflects the concept well. The original English term is kept in parentheses so users can still recognize it.         |
| Asset Event   | Ereignis zu Datenset (Asset) | Logical continuation of the translation for "Asset".                                                                                                                                                                          |
| Backfill      | Auffüllen                    | Reflects the technical meaning that missing or past runs are executed afterwards to fill gaps. Alternatives such as "Nachverarbeitung" would be less precise in meaning.                                                      |
| Bundle        | Bündel                       | Direct translation that fits well with the intended meaning of grouping related elements together.                                                                                                                             |
| Catchup       | Nachholen                    | Direct translation describing the concept of executing previously missed scheduled runs.                                                                                                                                      |
| Connection    | Verbindung                   | A technical term that translates directly into German and remains immediately understandable to users.                                                                                                                        |
| Dag ID        | Dag ID                       | "Dag" intentionally remains untranslated as it is a project-specific term. "ID" is capitalized according to German orthography conventions (Duden).                                                                           |
| Dag Run       | Dag Lauf                     | While "Run" frequently appears in code and logs, translating it improves readability in the UI. The established term "Dag" remains unchanged.                                                                                 |
| Dag Run ID    | Dag Lauf ID                  | Consistent derivation from the translation "Dag Lauf".                                                                                                                                                                        |
| Dag Processor | Dag Prozessor                | Direct translation of the technical concept. Alternatives such as "Verarbeiter" would sound unusual in this context.                                                                                                          |
| Task          | Task                         | The term is well established in the Airflow ecosystem and frequently appears in code and logs. Translating it as "Aufgabe" could make it harder to connect UI terms with code references.                                     |
| Task ID       | Task ID                      | Remains consistent with the decision to keep "Task" untranslated.                                                                                                                                                             |
| Task Instance | Task Instanz                 | "Instanz" is the common German technical term for a concrete execution or occurrence of an object.                                                                                                                            |
| Task Group    | Task Gruppe                  | Partial translation: "Task" remains the technical term while "Group" is translated to improve clarity for users.                                                                                                              |
| Tag           | Markierung                   | "Markierung" (marking/label) accurately describes the purpose of tagging Dags for better organization. Preferred over the English "Tag" as it is immediately understandable to German-speaking users.                        |
| XCom          | Task Kommunikation (XCom)    | The concept is described in German to improve clarity for new users. The original term remains in parentheses because it frequently appears in Airflow code and logs.                                                         |

### Admin & Configuration

| English Term           | German Translation                    | Rationale                                                                                      |
|------------------------|---------------------------------------|------------------------------------------------------------------------------------------------|
| Admin                  | Administrator                         | Full form used for clarity in a professional UI context.                                       |
| Configuration / Config | Konfiguration                         | Standard German technical term, widely understood.                                             |
| Connection Type        | Verbindungstyp                        | Compound noun following standard German word formation rules.                                  |
| Variable               | Variable                              | Identical in German; well understood in technical contexts.                                    |
| Pool Slots             | Pool Belegung                         | "Belegung" conveys the idea of occupied capacity within a pool.                                |
| Plugin                 | Plug-in                               | Hyphenated per Duden orthography rules for foreign compound words.                             |
| Secret Manager         | Secret-Manager                        | "Secret" remains untranslated as it is a widely used technical term; hyphenated per Duden.    |
| Environment Variable   | Umgebungsvariable                     | Standard German compound noun; well established in technical documentation.                    |
| Docs                   | Doku                                  | Common German abbreviation for "Dokumentation", appropriate for UI brevity.                   |

### Execution & Scheduling

| English Term    | German Translation                    | Rationale                                                                                                      |
|-----------------|---------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Deferred        | Delegiert                             | Reflects the concept of a task being handed off to an external system to wait.                                 |
| Executor        | Ausführungsumgebung                   | Describes the environment responsible for running tasks; "Ausführer" would be too literal and unusual.        |
| Executor Config | Konfiguration der Ausführungsumgebung | Full form kept for clarity in configuration contexts.                                                          |
| Map Index       | Planungs-Index                        | Hyphenated compound noun per German orthography; conveys positional reference in mapped tasks.                 |
| Scheduled       | Geplant                               | Standard past participle form; widely understood in scheduling contexts.                                       |
| Schedule        | Zeitplan                              | Direct compound noun; "Zeit" (time) + "Plan" (plan) accurately reflects the concept.                          |
| Scheduler       | Planer                                | Standard agent noun; "Zeitplaner" was considered but "Planer" is more concise and common in technical German. |
| Reschedule      | Neuplanung                            | "Neu" (new/re) + "Planung" (planning); standard German pattern for re-doing an action.                        |
| Trigger (verb)  | Auslösen                              | Standard German verb for initiating or firing an action.                                                       |
| Triggered       | Ausgelöst                             | Past participle form of "auslösen".                                                                            |
| Triggered By    | Ausgelöst durch                       | Standard German prepositional phrase for indicating the agent of an action.                                    |
| Triggering User | Benutzer der ausgelöst hat            | Relative clause construction; natural German phrasing for the user who initiated the action.                   |
| Trigger Rule    | Auslöse-Regel                         | Hyphenated compound; "Auslöse" derives from "auslösen" and pairs naturally with "Regel" (rule).               |
| Try Number      | Versuch Nummer                        | Direct translation; "Versuch" (attempt) is the standard German term.                                          |
| Max Tries       | Maximale Versuche                     | Adjective + plural noun; standard German pattern for expressing a maximum count.                               |
| Retries         | Wiederholungen                        | "Wiederholung" (repetition) accurately reflects the concept of retrying a failed task.                        |
| Queue           | Warteschlange                         | Standard German compound; "Warte" (wait) + "Schlange" (line/queue); widely used in technical contexts.        |
| Queued At       | Wartend seit                          | Present participle + preposition; natural German phrasing for "waiting since".                                 |
| Run After       | Gelaufen ab                           | Past participle + preposition; reflects execution starting after a given point in time.                        |
| Run Type        | Typ des Laufs                         | Genitive construction; natural German phrasing preferred over a direct compound.                               |
| Upstream        | Vorgänger                             | "Vorgänger" (predecessor) is the standard German term in workflow and graph contexts.                         |
| Downstream      | Nachfolger                            | "Nachfolger" (successor) is the standard German term in workflow and graph contexts.                          |

### Data & Time

| English Term        | German Translation          | Rationale                                                                                          |
|---------------------|-----------------------------|----------------------------------------------------------------------------------------------------|
| Data Interval Start | Datenintervall Start        | "Datenintervall" is a direct compound; "Start" is widely understood and used in technical German.  |
| Data Interval End   | Datenintervall Ende         | Consistent with "Datenintervall Start"; "Ende" is the standard German term for end.               |
| Duration            | Laufzeit                    | "Laufzeit" (runtime/duration) is the established German term for execution duration.               |
| Start Date          | Startdatum                  | Standard German compound; "Start" + "Datum" (date).                                               |
| End Date            | Enddatum                    | Standard German compound; "End" + "Datum" (date).                                                 |
| Logical Date        | Logisches Datum             | Adjective + noun; "logisch" is the standard German adjective form of "logical".                   |
| Timestamp           | Zeitstempel                 | Standard German compound; "Zeit" (time) + "Stempel" (stamp); widely used in technical contexts.   |
| Timezone            | Zeitzone                    | Standard German compound; "Zeit" (time) + "Zone"; widely used in technical contexts.              |
| Created At          | Erstellt um                 | Past participle + preposition; natural German phrasing for a creation timestamp.                   |
| Completed At        | Abgeschlossen um            | Past participle + preposition; "abgeschlossen" (completed/closed) is the standard term.           |
| Last Parsed         | Letztmalig eingelesen       | "Letztmalig" (most recently) + past participle; precise German phrasing for the last parse event. |
| Last Parse Duration | Letzte Dag Einlesedauer     | Compound noun; "Einlesedauer" (read-in duration) accurately reflects parsing time.                |
| Last Heartbeat      | Letztes Lebenszeichen       | "Lebenszeichen" (sign of life) is a natural German expression for a heartbeat signal.             |
| Latest Dag Version  | Letzte Dag Version          | "Letzte" (latest/last) + preserved technical terms; consistent with other "Dag" translations.     |
| Latest Run          | Letzter Lauf                | "Letzter" (latest/last) + "Lauf" (run); consistent with the translation of "Dag Run".            |
| Next Run            | Nächster Lauf               | "Nächster" (next) + "Lauf" (run); consistent with the translation of "Dag Run".                  |

### UI Elements & Actions

| English Term | German Translation | Rationale                                                                                     |
|--------------|--------------------|-----------------------------------------------------------------------------------------------|
| Add          | Hinzufügen         | Standard German verb for adding an item; infinitive form used for UI buttons per section 3.  |
| Delete       | Löschen            | Standard German verb for deleting; preferred over "Entfernen" for destructive actions.       |
| Edit         | Bearbeiten         | Standard German verb for editing; "Editieren" was considered but is less natural in German.  |
| Save         | Speichern          | Standard German verb for saving data.                                                         |
| Reset        | Zurücksetzen       | Standard German compound verb; "zurück" (back) + "setzen" (set); widely used in UIs.        |
| Cancel       | Abbrechen          | Standard German verb for cancelling an action; preferred over "Stornieren" in UI contexts.  |
| Confirm      | Bestätigen         | Standard German verb for confirming an action.                                                |
| Import       | Importieren        | Loan word adopted into German; widely understood in technical contexts.                       |
| Export       | Exportieren        | Loan word adopted into German; widely understood in technical contexts.                       |
| Search       | Suchen             | Standard German verb for searching.                                                           |
| Filter       | Filter / Filtern   | "Filter" as noun, "Filtern" as verb; both forms retained for flexibility across UI contexts. |
| Copy         | Kopieren           | Loan word adopted into German; standard term in UI contexts.                                  |
| Download     | Herunterladen      | Standard German compound verb; preferred over the English "Download" in formal UI contexts.  |
| Close        | Schließen          | Standard German verb for closing a panel or dialog.                                           |
| Expand       | Ausklappen         | Standard German compound verb; "aus" (out) + "klappen" (fold); natural for UI expand action. |
| Collapse     | Einklappen         | Standard German compound verb; "ein" (in) + "klappen" (fold); natural for UI collapse action.|

---

## 3. Tone and Register

- Use formal Standard German (Hochdeutsch).
- Always use formal address ("Sie"), never informal "du".
- Maintain a neutral, professional tone suitable for technical software interfaces.
- Avoid regional variants.

Buttons and UI actions use infinitive form:

Correct:

- Speichern
- Löschen
- Zurücksetzen

Incorrect:

- Speichere
- Lösche

---

## 4. Consistency Rules (DO / DON'T)

### DO

- Match tone and casing from existing `de/*.json` files.
- Preserve placeholders: `{{count}}`, `{{dagName}}`, `{{type}}`, etc.
- Keep all technical identifiers unchanged.
- Reuse established terminology.
- Follow proper hyphenation rules for terms like Plug-in.
- Always use formal address (Sie) for neutrality and professionalism.

### DON'T

- Do not write "DAG" — always "Dag".
- Do not invent synonyms if a translation already exists.
- Do not translate log level names.
- Do not change hotkey values.
- Do not switch to informal address ("du").

---

**Version:** 1.1 — incorporates reviewer feedback from PR #62363 (March 2026)
