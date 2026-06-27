# ConnectX Lab — Vorläufiger Projektplan

Stand: 2026-06-27 | Erstellt von: STELLA
Update: 2026-06-27 — DearPyGui ersetzt durch Streamlit (Klaus' Entscheidung). Scope bleibt, wird durch Klaus in einzelne kleine Tasks unterteilt.

---

## Überblick

ConnectX Lab ist ein persönliches Lern- & Forschungsprojekt zur praktischen Erkundung von Reinforcement-Learning-Algorithmen am Beispiel von Connect-X. Das Frontend wird als Streamlit-Web-App gebaut und auf dem VPS deployed — DearPyGui entfällt vollständig.

Stack-Entscheidungen:
- Frontend: Streamlit (Web, läuft auf VPS)
- Core/Agents/Training: Python
- Datenhaltung: SQLite
- Deployment: VPS (bestehende Infrastruktur von Klaus)

---

## Phase 0 — Projekt-Setup & Infrastruktur

### 0.1 Repository & Grundstruktur
- [ ] GitHub-Repository anlegen: `connectx-lab` (Public, MIT-Lizenz)
- [ ] Lokales Verzeichnis & Remote verknüpfen
- [ ] Monorepo-Grundstruktur anlegen:
  ```
  connectx-lab/
  ├── src/
  │   ├── core/          # Game-Engine, Board-Logik
  │   ├── agents/        # Alle Agenten-Implementierungen
  │   ├── training/      # Trainings-Skripte (externe Prozesse)
  │   ├── app/           # Streamlit-App (Screens/Pages)
  │   ├── db/            # Datenbankschicht (SQLite)
  │   └── utils/
  ├── data/
  │   ├── configs/       # Agent-YAML-Dateien
  │   ├── checkpoints/   # RL-Checkpoints
  │   └── agent_memory/  # Per-Agent SQLite DBs
  ├── tests/
  ├── docs/
  ├── requirements.txt
  ├── .gitignore
  └── README.md
  ```
- [ ] `.gitignore` konfigurieren (data/, checkpoints/, __pycache__, .env, *.db)
- [ ] `requirements.txt` anlegen (vorerst: streamlit, torch, pyyaml, pytest)
- [ ] `README.md` mit kurzem Projektziel befüllen
- [ ] Ersten Commit & Push

### 0.2 Entwicklungsumgebung
- [ ] Virtuelle Python-Umgebung einrichten (venv)
- [ ] Alle Dependencies installieren & testen
- [ ] Pytest-Grundkonfiguration anlegen (`pytest.ini`)

---

## Phase 1 — Game-Engine (Core)

Ziel: Vollständig testbare, standalone Connect-X Engine — kein GUI, kein RL, nur das Spiel.

### 1.1 Board-Logik
- [ ] `Board`-Klasse: konfigurierbares Feld (rows, cols, win_length)
- [ ] `make_move(col)` mit Validierung
- [ ] `check_win()` — effiziente Gewinnprüfung (horizontal, vertikal, diagonal)
- [ ] `get_valid_moves()`, `is_terminal()`, `clone()`
- [ ] Unit-Tests: Gewinnfälle, Unentschieden, ungültige Züge — >90% Coverage

### 1.2 Spielablauf
- [ ] `Game`-Klasse: verwaltet zwei Agenten, Game-Loop
- [ ] Ergebnis-Objekt: Züge als JSON-Array, Dauer, Gewinner
- [ ] Integrations-Tests: Komplette Spiele simulieren

---

## Phase 2 — Datenbankschicht

Ziel: Einheitliche SQLite-Basis für alle persistenten Daten.

- [ ] `DatabaseManager`-Klasse (WAL-Mode aktiviert: `PRAGMA journal_mode=WAL`)
- [ ] Schema anlegen: `games`, `agents`, `simulations`, `branches` Tabellen
- [ ] CRUD-Operationen für alle Tabellen
- [ ] Migrations-System (einfache Version-Tabelle)
- [ ] Unit-Tests für alle DB-Operationen

---

## Phase 3 — Referenz-Agenten & Agent-Interface

Ziel: Einheitliches Interface für alle Agenten + erste spielbare Agenten.

- [ ] `BaseAgent`-Interface definieren: `select_action(board) -> int`
- [ ] `RandomAgent`: zufällige gültige Züge
- [ ] `HeuristicAgent`: einfache Heuristik (Mitte bevorzugen, Gewinn/Blockierung prüfen)
- [ ] YAML-Konfigurationsschema definieren und Parser implementieren
- [ ] Agent aus YAML laden/speichern
- [ ] Agenten in DB registrieren

---

## Phase 4 — Streamlit-App Grundstruktur

Ziel: Lauffähige Streamlit-App mit Navigation — noch kein vollständiger Content.

- [ ] Streamlit multi-page App einrichten (`pages/`-Verzeichnis)
- [ ] Gemeinsamer Session-State, DB-Verbindung, Config
- [ ] Seite: Konfiguration (Board-Parameter, Spielmodus)
- [ ] Seite: Agent-Management (Liste, Anlegen aus YAML, Löschen)
- [ ] Seite: Simulation (Agent A vs. Agent B, num_games, Start)
- [ ] Simulationsergebnisse in DB schreiben

---

## Phase 5 — Minimax-Agent

Ziel: Erster klassischer Suchalgorithmus als Agent.

- [ ] Minimax mit Alpha-Beta-Pruning
- [ ] Tiefenbeschränkung, konfigurierbar via YAML
- [ ] Heuristik-Funktion für nicht-terminale Zustände
- [ ] Optionale Transpositionstabelle (Zobrist-Hash)
- [ ] Tests und Vergleich gegen Random/Heuristic

---

## Phase 6 — Replay & Branch (Streamlit-Seite)

- [ ] Spiele aus DB laden und Step-by-Step abspielen (Streamlit-Slider)
- [ ] Branch-Funktion: ab beliebigem Zug neue Variante starten
- [ ] Branch in DB speichern

---

## Phase 7 — DQN-Agent & Training-Pipeline

*(Skizze — Details folgen in separatem Task)*

- DQN-Implementierung (PyTorch): Replay-Buffer, Target-Network, Epsilon-Greedy
- Training als externer Prozess (subprocess)
- Checkpoint-System (save/load)
- Training-Monitor in Streamlit: Live-Plots via st.line_chart + Polling

---

## Phase 8 — Erweiterte RL-Algorithmen

*(Skizze)*

- Policy Gradient / PPO
- MCTS (Monte Carlo Tree Search)
- Vergleichs-Simulationen über alle Algorithmen

---

## Phase 9 — Auswertung & Export

*(Skizze)*

- Auswertungs-Dashboard in Streamlit
- PDF-Export: Jinja2 HTML → WeasyPrint (früh auf VPS testen!)
- Statistiken und Grafiken pro Agent/Algorithmus

---

## Phase 10 — Deployment & Veroeffentlichung

*(Skizze)*

- Streamlit-App auf VPS deployen (systemd-Service oder Docker)
- Nginx Reverse-Proxy, HTTPS
- Öffentlich zugängliche URL

---

## Offene Entscheidungen

1. Welcher RL-Algorithmus steht nach Minimax als nächstes an? (DQN empfohlen)
2. Trainings-Prozess: subprocess vs. threading — Entscheidung vor Phase 7
