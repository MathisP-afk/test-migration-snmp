# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Projet universitaire SAE 501-502 (BUT RT3, 2025-2026) — Outil logiciel de gestion de trames SNMP v2c (puis v3) sur un réseau local. Le logiciel capture, stocke, analyse et visualise le trafic SNMP en temps réel avec détection d'anomalies de sécurité. Ecrit en Python 3.10+.

**Exigences du cahier des charges (clients : S. Druon, C. Borelly, F. Comby) :**
- Interface graphique
- Base de données
- API REST
- Documentation utilisateur et développeur pour chaque composant
- Solution de déploiement

**Répartition des rôles :**
- Etudiant 1 : partie réseau + sécurité, analyse de trames, base de données
- Etudiant 2 : API REST + sécurité, interface graphique (affichage/émission de trames, recherche), détection de comportements anormaux
- Commun : spécifications, documentation, gestion de projet, Git + tests unitaires

## Commands

### Install dependencies
```bash
pip install -r requirements.txt
```

### Run the API server (SQLite)
```bash
cd "API + BDD"
uvicorn snmp_api_improved:app --host 0.0.0.0 --port 8000 --ssl-keyfile ssl/key.pem --ssl-certfile ssl/fullcert.pem
```

### Run the SNMP sniffer
```bash
python RECEIVER/snmp_sniffer_mt.py -a https://<API_URL> -k <API_KEY> [-i <interface>] [-w <num_workers>]
```

### Run the GUI
```bash
python snmp_fletgui.py
```

### Run tests
```bash
export PYTHONPATH="$(pwd)/API + BDD"
python -m unittest discover tests
```

### Lint
```bash
export PYTHONPATH="$(pwd)/API + BDD"
pylint --disable=C,R,W0703,E0401 "RECEIVER/snmp_sniffer_mt.py"
pylint --disable=C,R,W0703,E0401 "API + BDD/snmp_api_improved.py"
```

### Generate an API key
```bash
cd "API + BDD" && python cle.py
```

## Architecture

```
RECEIVER/snmp_sniffer_mt.py    ──POST /snmp/v2c/add──>    API + BDD/snmp_api_improved.py
(Scapy packet capture,                                     (FastAPI REST API,
 multithreaded workers,                                     Bearer token auth)
 OID decoding,                                                     │
 anomaly severity scoring)                                         ▼
                                                           API + BDD/snmp_database.py
                                                           (SQLite DB layer)
                                                                   │
                                                                   ▼
                                                           snmp_fletgui.py
                                                           (Flet GUI - reads DB directly)
```

**Data flow:** The sniffer captures UDP 161/162 packets via Scapy in promiscuous mode, parses them, scores anomaly severity (NORMAL/SUSPECT/ELEVEE/CRITIQUE), queues them in a thread-safe `SNMPPacketQueue`, and worker threads batch-POST to the FastAPI API. The API validates Bearer tokens (API keys hashed with SHA-512 in DB) and persists packets. The Flet GUI reads directly from SQLite to display dashboards and traffic.

**Database schema (3 tables):** `utilisateurs` (users with SHA-512 hashed passwords), `paquets_recus` (SNMP packets with full metadata, VarBinds as JSON), `cles_API` (API key hashes).

**Three deployment variants exist:**
- `API + BDD/` — Main SQLite-backed API + database
- `Central_Postgre/` — PostgreSQL variant (same interface, uses `psycopg2` which is not in requirements.txt)
- `Centrale_SQLIte/` — Newer SQLite GUI variant with web interface (`snmp_gui_web.py`)

## CI/CD

GitHub Actions pipeline (`.github/workflows/ci.yml`) runs on push/PR to `main` or `preprod`: installs Python 3.10, runs pylint on sniffer and API, then runs unit tests.

## Notes

- SSL certificates are expected at `API + BDD/ssl/key.pem` and `API + BDD/ssl/fullcert.pem`.
- The `PYTHONPATH` must include `"API + BDD"` (directory has a space) when running tests or linting.
- The project is in French (variable names, comments, UI labels).
