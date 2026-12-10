### Einsteiger-Anleitung: Claude Code CLI & Skills.sh

Ich zeige dir das Ganze so, dass du direkt mit der Entwicklung eigener Projekte anfangen kannst, auch wenn du bisher noch nie mit Claude Code gearbeitet hast.

Wir gehen von einer bereits installierten Umgebung aus. Du musst also nichts neu installieren.

Mein Ziel ist, dass du am Ende nicht nur einfache Prompts eingeben kannst, sondern Claude Code möglichst vollständig beherrschst – inklusive Skills, Agents, MCP-Servern, Hooks, Projektregeln und Automatisierungen.

### 1\. Claude Code verstehen

![\[바이브 코딩\] #5: 실전 Day 2-3 - 백엔드 완성 그리고 배포 — 오늘도 개발중입니다](https://images.openai.com/static-rsc-4/ElqV9ilNNX-xT4JxqoZXLCVeljwpvRhNjv9NM3reIQqbgQd6yruEYiqz4kvdZ_KKOazUeUoi-8F5riA6voFiPnYmCGNz1t9DHZA_EqGyarOfbWje6ahqtwdt_MbgH0PdQ6emN5VwMDnKK40zRRuP6jC7rkeUfVEor7boX_YI-fJqM2BscK9nNw1WGNYHIPRc?purpose=fullsize)

Claude Code ist ein KI-Programmierassistent, der direkt in deinem Terminal arbeitet.

Du musst nicht selbst jede einzelne Codezeile schreiben. Stattdessen kannst du Claude beispielsweise sagen:

> Erstelle mir eine vollständige FastAPI-Anwendung mit PostgreSQL, Docker Compose und einer Angular-Oberfläche. Richte eine saubere Projektstruktur ein und dokumentiere die Installation.

Claude kann dann:

* Dateien erstellen und bearbeiten.

* Bestehenden Code analysieren.

* Fehler suchen und beheben.

* Terminal-Befehle ausführen.

* Pakete installieren.

* Tests schreiben und ausführen.

* Git-Repositories verwalten.

* Größere Projekte planen und umsetzen.

Wichtig: Claude Code ist nicht einfach nur ein Chatbot. Es kann tatsächlich in deinem Projektverzeichnis arbeiten.

### 2\. Die wichtigsten Terminal-Befehle

Öffne dein Terminal und navigiere zunächst in einen Projektordner.

```bash
mkdir mein-projekt
cd mein-projekt
```

Starte Claude Code:

```bash
claude
```

Jetzt befindest du dich in der interaktiven Claude-Code-Oberfläche.

### Die wichtigsten Befehle

| Befehl       | Funktion                          |
| ------------ | --------------------------------- |
| /help        | Hilfe und Befehlsübersicht        |
| /clear       | Unterhaltung zurücksetzen         |
| /compact     | Gespräch zusammenfassen           |
| /status      | Status und Konfiguration anzeigen |
| /model       | KI-Modell wechseln                |
| /permissions | Berechtigungen verwalten          |
| /config      | Einstellungen öffnen              |
| /cost        | Token- und Kostenübersicht        |
| /doctor      | Installation überprüfen           |
| /init        | Projektregeln erstellen           |
| /memory      | Projektwissen verwalten           |
| /skills      | Verfügbare Skills anzeigen        |
| /agents      | Agents verwalten                  |

Nicht jeder Befehl ist in jeder Version verfügbar. `/help` zeigt dir die tatsächlich verfügbaren Befehle.

Mein Tipp: Pro Projekt ein eigenes Verzeichnis und darin eine eigene Claude-Code-Sitzung verwenden.

### 3\. Wie du richtig mit Claude kommunizierst

Du musst keine komplizierten Prompts schreiben. Beschreibe einfach dein Ziel.

Es gibt aber einen großen Unterschied zwischen diesen beiden Anfragen:

Schlecht

„Mach mir eine Website.“

Besser

„Erstelle mir eine moderne Verwaltungswebsite mit FastAPI als Backend, Angular als Frontend und PostgreSQL als Datenbank. Nutze Docker Compose für den Betrieb. Achte auf eine modulare Architektur, sichere Authentifizierung und eine verständliche Dokumentation. Implementiere das Projekt vollständig und teste die wichtigsten Funktionen.“

### Die wichtigsten Arbeitsweisen

1\. Erst planen lassen

```text
Analysiere meine Anforderungen und erstelle zunächst
einen vollständigen Implementierungsplan.
Ändere noch keine Dateien.
```

2\. Anschließend umsetzen

```text
Setze den erstellten Plan vollständig um.
Arbeite selbstständig und teste deine Implementierung.
```

3\. Fehler beheben

```text
Analysiere den Fehler, finde die Ursache und behebe ihn.
Prüfe anschließend, ob die Anwendung wieder funktioniert.
```

4\. Bestehenden Code verstehen

```text
Analysiere das gesamte Projekt und erkläre mir
die Architektur, die wichtigsten Dateien und
wie die einzelnen Komponenten zusammenarbeiten.
```

Du kannst jederzeit nachfragen, warum Claude etwas auf eine bestimmte Weise implementiert hat.

### 4\. Skills.sh – Claude neue Fähigkeiten geben

![Agent Skills: The Open Standard for AI Capabilities | blog | inference shell](https://images.openai.com/static-rsc-4/fYyIsEzs0dXfFPjqseSBysvcRKJKk3PRlyiN_ixFYh_GYQs89iDa6RRR41sLcP7Q5rsv8z_WNVHjjcMCVsf4qdGFMeFU3NdGd4u4FDCH5aGTs94O2GaUyBKDKUAgXaMwFQ52sG8BGyWvwdI-KNIchX14NVdfZfmTihbNtS86fnx4NG86esy80XexXF898IOp?purpose=fullsize)

Das ist einer der interessantesten Teile!

Auf [skills.sh](https://skills.sh/?utm_source=chatgpt.com) findest du sogenannte Skills.

Ein Skill ist im Grunde eine Anleitung, die Claude beibringt, eine bestimmte Aufgabe besonders gut auszuführen.

Beispiele:

| Skill                | Was Claude damit kann                 |
| -------------------- | ------------------------------------- |
| Frontend Design      | Moderne Websites gestalten            |
| React Best Practices | Sauberen React-Code schreiben         |
| Backend Development  | Backend-Architekturen umsetzen        |
| SEO                  | Websites für Suchmaschinen optimieren |
| Code Review          | Deinen Code überprüfen                |
| Database Design      | Datenbanken sinnvoll strukturieren    |
| Git Workflow         | Git und GitHub professionell nutzen   |

Ein Skill kann neben einer `SKILL.md` auch Skripte, Vorlagen und weitere Dokumentationsdateien enthalten.

### Skills suchen

Du kannst direkt im Terminal suchen:

```bash
npx skills find
```

Oder gezielt nach etwas suchen:

```bash
npx skills find python
npx skills find frontend
npx skills find docker
npx skills find security
```

### Skill installieren

Nehmen wir an, du möchtest einen Frontend-Design-Skill installieren:

```bash
npx skills add vercel-labs/agent-skills --skill frontend-design -a claude-code
```

Dabei bedeutet:

* `skills add`: Skill installieren.

* `vercel-labs/agent-skills`: Repository, aus dem der Skill stammt.

* `--skill frontend-design`: Gewünschten Skill auswählen.

* `-a claude-code`: Für Claude Code installieren.

Du kannst Skills entweder nur für ein Projekt oder global installieren.

Nur für das aktuelle Projekt:

```bash
npx skills add vercel-labs/agent-skills --skill frontend-design -a claude-code
```

Global für deine Projekte:

```bash
npx skills add vercel-labs/agent-skills --skill frontend-design -a claude-code -g
```

Global installierte Skills stehen dir projektübergreifend zur Verfügung. GitHub +1

### Installierte Skills verwalten

| Befehl                  | Funktion                     |
| ----------------------- | ---------------------------- |
| npx skills list         | Installierte Skills anzeigen |
| npx skills find         | Neue Skills suchen           |
| npx skills check        | Updates prüfen               |
| npx skills update       | Skills aktualisieren         |
| npx skills update --all | Alle Skills aktualisieren    |
| npx skills remove       | Skills entfernen             |
| npx skills --help       | Hilfe anzeigen               |

### Wie verwendest du einen Skill?

Nach der Installation startest du Claude Code neu beziehungsweise öffnest eine neue Sitzung.

Anschließend kannst du:

* `/skills` eingeben, um verfügbare Skills anzuzeigen.

* Einen Skill mit seinem Slash-Befehl aufrufen, sofern er einen hat.

* Claude eine passende Aufgabe geben, damit es einen automatisch anwendbaren Skill erkennt.

Beispiel:

```text
/frontend-design

Erstelle mir ein modernes Dashboard für meine
Arbeitszeiterfassung mit Angular.
```

Nicht jeder Skill muss manuell aufgerufen werden. Claude kann anhand der Beschreibung erkennen, wann ein Skill relevant ist.

Wichtig: Installiere nicht blind jeden Skill. Skills sind fremde Inhalte und können auch problematische Anweisungen oder Skripte enthalten. Prüfe insbesondere unbekannte Quellen und deren Dateien, bevor du sie ausführst. Claude Help Center +1

### 5\. CLAUDE.md – Das Gedächtnis deines Projekts

Das ist eine der wichtigsten Funktionen überhaupt.

Mit einer `CLAUDE.md` kannst du Claude dauerhaft erklären, wie dein Projekt aufgebaut ist und wie es arbeiten soll.

Erstelle sie ganz einfach mit:

```text
/init
```

Claude analysiert dein Projekt und erstellt eine passende Datei.

Beispiel für den Inhalt:

```markdown

# Projektregeln

## Technologie
- Backend: Python FastAPI
- Frontend: Angular
- Datenbank: PostgreSQL
- Betrieb: Docker Compose

## Programmierregeln
- Schreibe modularen und sauberen Code.
- Vermeide unnötige Duplikate.
- Verwende sprechende Variablennamen.
- Schreibe wichtige Funktionen mit Kommentaren.
- Berücksichtige Sicherheit und Fehlerbehandlung.

## Arbeitsweise
- Analysiere zuerst die bestehende Architektur.
- Ändere keine funktionierenden Funktionen unnötig.
- Führe nach Änderungen passende Tests aus.
- Behebe Fehler selbstständig.
- Aktualisiere die Dokumentation.
- Verwende keine Platzhalter oder TODO-Implementierungen.
```

Der Vorteil: Du musst diese Informationen nicht bei jeder neuen Unterhaltung erneut erklären.

### 6\. Agents – Mehrere KI-Spezialisten einsetzen

Agents sind spezialisierte KI-Unterassistenten, die Claude für bestimmte Aufgaben einsetzen kann.

Stell dir beispielsweise vor, du entwickelst eine komplette Anwendung.

Du kannst unterschiedliche Agents einsetzen:

Hauptagent – Claude

Koordiniert das Projekt und verteilt Aufgaben.

Backend-Agent

Kümmert sich um FastAPI, Datenbanken und APIs.

Frontend-Agent

Entwickelt die Benutzeroberfläche.

Security-Agent

Prüft Sicherheitslücken und Authentifizierung.

Testing-Agent

Schreibt Tests und überprüft die Anwendung.

Du kannst Claude beispielsweise sagen:

```text
Nutze Subagents, um mein Projekt parallel zu analysieren.

Lass einen Agent die Backend-Architektur untersuchen,
einen das Frontend analysieren und einen die Sicherheit
überprüfen.

Fasse anschließend alle Ergebnisse zusammen und
erstelle einen gemeinsamen Verbesserungsplan.
```

Mit `/agents` kannst du eigene Agents verwalten und erstellen. Claude Help Center +1

### 7\. MCP – Claude mit anderen Anwendungen verbinden

MCP steht für Model Context Protocol.

Damit kann Claude externe Programme und Dienste verwenden.

Beispiele:

* GitHub: Repositories, Issues und Pull Requests verwalten.

* Datenbanken: Daten abfragen.

* Browser: Websites untersuchen.

* APIs: Externe Dienste verwenden.

* Weitere Entwicklungswerkzeuge anbinden.

Du kannst MCP-Server über die CLI hinzufügen:

```bash
claude mcp add
```

Die konkrete Konfiguration hängt vom jeweiligen Server ab.

Mit:

```text
/mcp
```

kannst du deine verbundenen MCP-Server verwalten und deren Verbindungsstatus überprüfen.

Claude Help Center +1

### 8\. Hooks – Automatisierungen

Hooks sind besonders interessant, wenn du größere Projekte entwickelst.

Sie führen bestimmte Aktionen automatisch aus, wenn etwas passiert.

Beispiele:

| Ereignis                      | Automatische Aktion      |
| ----------------------------- | ------------------------ |
| Datei wurde geändert          | Code formatieren         |
| Claude beendet eine Aufgabe   | Tests ausführen          |
| Claude startet                | Projektstatus prüfen     |
| Claude führt einen Befehl aus | Sicherheitsprüfung       |
| Claude wartet auf Eingabe     | Desktop-Benachrichtigung |

Hooks werden in der Claude-Code-Konfiguration eingerichtet.

Du kannst Claude sogar bitten:

```text
Richte einen Hook ein, der nach jeder Änderung
an Python-Dateien automatisch Ruff ausführt.

Wenn Fehler auftreten, soll Claude diese analysieren
und beheben.
```

Hooks sind besonders praktisch, weil sie unabhängig davon arbeiten, ob Claude gerade daran denkt. Claude by Anthropic +1

### 9\. Weitere Funktionen, die du unbedingt kennen solltest

Hier sind einige Funktionen, die dir im Alltag viel Arbeit ersparen.

| Funktion    | Erklärung                                             |
| ----------- | ----------------------------------------------------- |
| /plan       | Erstellt einen Plan, bevor Claude Änderungen vornimmt |
| /rewind     | Änderungen und Unterhaltung zurücksetzen              |
| /diff       | Änderungen am Code ansehen                            |
| /context    | Anzeigen, wie viel Kontext verbraucht wird            |
| /resume     | Frühere Sitzung fortsetzen                            |
| /compact    | Unterhaltung zusammenfassen und Kontext freigeben     |
| /export     | Unterhaltung exportieren                              |
| /btw        | Kurze Zwischenfrage stellen                           |
| @Datei      | Eine bestimmte Datei im Prompt referenzieren          |
| Shift + Tab | Zwischen Arbeits- und Berechtigungsmodi wechseln      |

Besonders empfehlenswert: `/plan`, `/rewind`, `/diff` und `/context`. Claude Help Center +1

### Berechtigungen verstehen

Claude kann Dateien verändern und Befehle ausführen. Deshalb solltest du wissen, was die Berechtigungen bedeuten.

* Plan Mode: Claude plant und analysiert, ohne Änderungen vorzunehmen.

* Standard: Claude fragt bei entsprechenden Aktionen nach Freigabe.

* Accept Edits: Dateiänderungen werden automatisch akzeptiert.

* Bypass Permissions: Umgeht Berechtigungsabfragen.

Meine Empfehlung: Nutze am Anfang den normalen Modus. Aktiviere nicht blind Bypass Permissions. Insbesondere bei Terminal-Befehlen, Löschaktionen und Installationsskripten solltest du aufpassen.

### 10\. Mein empfohlener Workflow für jedes neue Projekt

So würde ich zukünftig jedes deiner Projekte beginnen:

* Projektordner erstellen

    ```bash
    mkdir neues-projekt
    cd neues-projekt
    claude
    ```

* Projekt initialisieren

    ```text
    /init
    ```

    Claude erstellt deine Projektregeln.

* Plan erstellen

    ```text
    /plan
    ```

    Beschreibe deine Anwendung und lasse Claude die Architektur planen.

* Skills installieren

    Suche auf skills.sh nach passenden Skills und installiere sie.

* Entwicklung starten

    Lass Claude die Anwendung Schritt für Schritt implementieren.

* Agents einsetzen

    Lass Backend, Frontend, Tests und Sicherheit parallel überprüfen, wenn das sinnvoll ist.

* Tests und Kontrolle

    ```text
    /diff
    ```

    Überprüfe Änderungen und lasse alle relevanten Tests ausführen.

* Projekt abschließen

    Lass Claude Dokumentation aktualisieren, Fehler beheben und einen Git-Commit vorbereiten.

### 11\. Nützliche Webseiten

Diese Seiten würde ich mir als Lesezeichen speichern:

![Bull Theory (@BullTheoryio) on X](https://images.openai.com/static-rsc-4/ZZ1-wZbEarQ8SJtagWd5F63k0JqMXvtpuAA8wqPiPXCumbCmRwX1w7cMnhVSCY1RAKuEbyURpJg4GxgiyxPt7lXcygPbwJv68FhJug16CNfu3w38VpRnUWN9Lt2mImXwz4n41AosPQbK_QDsF1QxWBb9q_ZBLQvReQ8MIMC0d4byDYevjYNEgEYkcoCTs8iz?purpose=fullsize)

Claude Code Dokumentation

Offizielle Anleitung und Referenz

[Dokumentation öffnen](https://code.claude.com/docs?utm_source=chatgpt.com)

![Vercel Labs: AI Agent Skills · Luma](https://images.openai.com/static-rsc-4/IZGzeb_JTdbQowX_wNQ2sEj0PSDb-kSplJW06jZDQOL2tqy-NR037UK0pY8lUgmNbd0PsH2Q7V4Nx15mhSPPWiQmm8G4gyPW30z7i-v33AE-tfiTYLMaB7gNO9zKC50xOAVdk1sPwLnHjeM2oxBqIudd7yWHQlPngAJAN7IY-7uuL3YrI7zqSG6e5qztFWLA?purpose=fullsize)

Skills.sh

Skills entdecken und installieren

[Skills durchsuchen](https://skills.sh/?utm_source=chatgpt.com)

![Microsoft to acquire GitHub - AfterDawn](https://images.openai.com/static-rsc-4/MQxBAceGnrUEa4aVYtruFN9023LDri6zwP0riUdkhozgQlDZr5pSjhV80Bw7bGSRJbX3q8HIL-_DEnJVkQp0R8Uc_BE_R-LJUvdgSIVU0wUUviW6N-SykoKlMvY_cSkwsPRwaeCKImnN-Rn-5r80G6ZcC9MFlmuAI2dkxWTMrpjpoOccSANo_rLDTpqgRwGH?purpose=fullsize)

GitHub Agent Skills

Beispielhafte Skill-Sammlungen

[Repository ansehen](https://github.com/vercel-labs/agent-skills?utm_source=chatgpt.com)

![Anthropic Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/P3KJFixBuCbXUtw52uqxmp_7D5HWB9ThEMMLFZQE6SzH9Qot0nNUk6rV7fvIvl66Z0g2GmLF65kpuakZ0_-8qLFc5dLDTg7dL8vT4Fb-VA62RL08eWOetwsMQgERX3il7HrA2udp23hQksBb9pCaJYYNLe9zf5_LoXl5p0FEWsL0n4bhfB9Cj95rVX7gP0UC?purpose=fullsize)

MCP

Externe Dienste und Tools verbinden

[MCP Dokumentation](https://modelcontextprotocol.io/?utm_source=chatgpt.com)

### 12\. Mein Vorschlag: Richte Claude Code richtig ein

Du hast jetzt die Grundlagen. Wenn du wirklich den vollen Funktionsumfang nutzen möchtest, würde ich dir als Nächstes eine komplette Entwicklerumgebung einrichten.

Ich würde dabei folgende Dinge berücksichtigen:

* CLAUDE.md: Globale Regeln für deine Programmierprojekte.

* Skills: Eine sinnvolle Sammlung für Python, FastAPI, Angular, Docker, PostgreSQL, Git und Webdesign.

* Agents: Spezialisten für Architektur, Entwicklung, Security und Testing.

* MCP: GitHub und weitere sinnvolle Entwicklungsintegrationen.

* Hooks: Automatische Formatierung, Tests und Qualitätsprüfungen.

* Git: Sicherungen und kontrollierte Änderungen.

* Permissions: Sinnvolle Berechtigungen, ohne Claude unnötig einzuschränken.

Eine Frage habe ich noch:

Auf welchem Betriebssystem verwendest du Claude Code CLI?

1\. Dein Betriebssystem

Windows 11 mit WSL2

Windows 11 direkt (PowerShell)

Linux

macOS

2\. Wo sollen die Einstellungen gelten?

Global und pro Projekt

Nur global

Nur pro Projekt

Einrichtung vorbereiten

Dann können wir daraus eine richtige Claude-Code-Entwicklungsumgebung machen, mit der du direkt größere Projekte umsetzen kannst.
