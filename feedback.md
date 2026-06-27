# ConnectX Lab — Kritisches Feedback zur Projektstruktur

Stand: 2026-06-27 | Erstellt von: STELLA

---

## Vorab

Das Projekt ConnectX Lab ist eine ambitionierte und gut durchdachte Idee. Die Ziele sind klar, die Domäne lehrreich, und die Intention — RL-Algorithmen praktisch zu begreifen und vergleichen — ist ein solides Fundament für ein Portfolio-Projekt. Dieses Feedback ist deshalb kein Angriff, sondern eine ehrliche Einschätzung mit dem Ziel, das Projekt realistisch und erfolgreich zu machen.

---

## 1. DearPyGui ist eine riskante Wahl für ein langfristiges Projekt

**Problem:**
DearPyGui ist eine Desktop-GUI-Library. Das Projekt hat aber explizit das langfristige Ziel, als öffentlich zugängliche **Web-App auf einem VPS** zu laufen. Diese beiden Ziele sind inkompatibel: DearPyGui kann nicht im Browser ausgeführt werden. Das bedeutet, dass zu einem späteren Zeitpunkt entweder (a) eine komplett neue Web-Schicht gebaut werden muss, die alle GUI-Funktionalitäten nachbildet, oder (b) das Projekt auf seine Desktop-Version reduziert bleiben muss.

**Risiko:**
Wenn ein erheblicher Teil der Arbeit in Screen-Design und DearPyGui-Integrations-Details geflossen ist, ist der Schritt zur Web-App kein "Upgrade" mehr — es ist ein Neubau.

**Empfehlung:**
Entscheidung jetzt treffen, nicht später:
- **Option A:** Das Projekt bleibt dauerhaft ein Desktop-Tool. Web-Deployment wird explizit aus dem Scope gestrichen.
- **Option B:** Von Anfang an auf ein Web-Framework setzen (z.B. FastAPI + einfaches HTML-Frontend oder Streamlit für wissenschaftliche Visualisierungen). DearPyGui fällt dann weg.
- **Option C (Aufwändig):** Backend (Core, Agents, DB, Training) strikt von Frontend trennen. DearPyGui als Desktop-Frontend jetzt, Web-Frontend später mit denselben APIs. Dieser Weg ist der sauberste, aber auch der aufwändigste.

**Empfehle Option B oder C** — Option A verschwendet schlicht das Ziel "öffentliche Web-App".

---

## 2. Der Scope ist für ein Lernprojekt zu groß

**Problem:**
Das Projektdokument beschreibt 6 Screens, SQLite-Datenbankschicht mit 4 Tabellen, YAML-Konfigurationssystem, 5+ Agenten-Algorithmen (Random, Heuristic, Minimax, DQN, PPO, MCTS), PDF-Export via WeasyPrint, Branch-Replay-System, Checkpoint-Management und Web-Deployment. Das ist kein "persönliches Lernprojekt" — das ist ein Forschungs-Tool.

**Risiko:**
Das Projekt wird von Klaus niemals fertiggestellt werden. Nicht weil Klaus unfähig ist, sondern weil der Scope zu groß ist, um ihn neben anderen Projekten und Lernzielen durchzuhalten. Das Risiko ist ein halbfertiges, nie deployed gewesenes System, das irgendwann aufgegeben wird.

**Empfehlung:**
Radikale MVP-Definition. Vorschlag:
- **MVP:** Board-Engine + RandomAgent + HeuristicAgent + einfache CLI-Simulation + DQN-Agent trainierbar. Kein GUI. Kein Web. Lernziel (RL verstehen) vollständig erreichbar.
- Jeder weitere Schritt (GUI, Web, weitere Algorithmen) ist eine eigene Iteration, die *nach erfolgreichem MVP* entschieden wird.

---

## 3. SQLite ist gut gewählt, aber die Architektur verdient aufmerksamkeit

**Problem:**
Die Datenbank-Tabellen sind sauber definiert. Aber der `DatabaseManager` ist als Singleton beschrieben. In der Kombination mit dem Training als "externem Prozess" und DearPyGui als pollendem UI entstehen potenzielle SQLite-Locking-Probleme (SQLite unterstützt nur begrenztes Concurrent-Writing). Das ist ein klassischer Fehler, der spät im Projekt auftaucht.

**Empfehlung:**
- WAL-Mode (Write-Ahead Logging) für SQLite von Anfang an aktivieren: `PRAGMA journal_mode=WAL;`
- Training-Prozess und GUI-Prozess schreiben nie gleichzeitig in dieselbe Tabelle — dieses Constraint explizit im Design dokumentieren.

---

## 4. Das "Branching"-Feature ist schon Komfort, kein MVP

**Problem:**
Das Replay-Branch-System (Screen 3, `branches`-Tabelle) ist konzeptuell interessant, aber für das primäre Lernziel (RL-Algorithmen vergleichen) nicht notwendig. Es kostet erhebliche Entwicklungszeit.

**Empfehlung:**
Ins Backlog verschieben. Erst wenn Simulation, Training und Auswertung funktionieren.

---

## 5. Fehlende Evaluation: Was bedeutet "besser"?

**Problem:**
Das Projekt will Algorithmen "vergleichen" — aber das Dokument definiert nicht klar, welche Metrik dafür maßgeblich ist. Win Rate gegen RandomAgent? ELO-System? Durchschnittliche Spiellänge? Explorations-Effizienz beim Training?

**Risiko:**
Ohne klare Erfolgsdefinition ist jeder Vergleich subjektiv und die "Auswertung" (Screen 6) wird nie fertig, weil unklar ist, was sie zeigen soll.

**Empfehlung:**
Jetzt, vor Beginn der Implementierung, eine klare Evaluationsmetrik definieren. Vorschlag: **Win Rate gegen einen festen Referenzagenten (HeuristicAgent)** als primäre Metrik.

---

## 6. Kleinere Anmerkungen

- **YAML für Agent-Konfiguration:** Gut. Aber sicherstellen, dass das Schema versioniert wird — sonst entstehen Kompatibilitätsprobleme zwischen alten und neuen Checkpoints.
- **DearPyGui als Polling-UI:** Das Polling-Muster (dpg.set_value() im GUI-Thread via externen Prozess) ist prinzipiell korrekt, aber fehleranfällig, wenn der externe Prozess crasht. Robuste Error-States im GUI von Anfang an einplanen.
- **WeasyPrint für PDF:** WeasyPrint hat bekannte Probleme auf manchen VPS-Umgebungen (fehlende System-Libraries). Früh testen, ob das auf Klaus' VPS funktioniert.

---

## Zusammenfassung

| Bereich | Bewertung | Handlung |
|---|---|---|
| DearPyGui vs. Web | Widerspruch zum Langzeitziel | Entscheidung treffen: Desktop ODER Web-first |
| Scope | Zu groß für Lernprojekt | Radikales MVP definieren |
| SQLite-Architektur | Solide, aber ein Pitfall | WAL-Mode aktivieren, kein Concurrent-Write |
| Branching-Feature | Nice-to-have, kein MVP | Ins Backlog schieben |
| Evaluationsmetrik | Fehlt | Vor Implementierung definieren |

Das Projekt hat das Potenzial zu einem wirklich guten Portfolio-Stück. Aber es muss schlanker gestartet werden — lieber ein klar funktionierendes System mit 2 Algorithmen als ein halbfertiges mit 5.

— STELLA
