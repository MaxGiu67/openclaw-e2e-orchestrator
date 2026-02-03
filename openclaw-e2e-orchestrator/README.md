# OpenClaw E2E Orchestrator

Sistema di test E2E automatizzato che usa **Claude Code** con browser automation reale (Chrome).

## Architettura

```
┌─────────────────────────────────────────────────────────────────┐
│                    MACCHINA TEST                                 │
│                                                                  │
│  OpenClaw Gateway                                                │
│       │                                                          │
│       │ Heartbeat ogni 30 secondi                               │
│       ▼                                                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  MONITOR (skill git-monitor)                              │   │
│  │                                                           │   │
│  │  1. git fetch origin main                                 │   │
│  │  2. Leggi ultimo commit                                   │   │
│  │  3. Se contiene "fai test" → trigger                      │   │
│  └──────────────────────────────────────────────────────────┘   │
│                           │                                      │
│                           │ trigger                              │
│                           ▼                                      │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  AGENTE TEST E2E (skill e2e-test)                        │   │
│  │                                                           │   │
│  │  Loop:                                                    │   │
│  │  1. Leggi specifiche .claude/e2e-tests/E2E-*.md          │   │
│  │  2. Apri Chrome (browser reale)                          │   │
│  │  3. Esegui test                                          │   │
│  │  4. Se PASS → commit "ok"                                │   │
│  │  5. Se FAIL → analizza, correggi, retry                  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## Differenze da BMAD/Ralph Loop

| Aspetto | BMAD (Ralph) | OpenClaw E2E |
|---------|--------------|--------------|
| Esecutore test | Playwright (script) | Claude Code (browser reale) |
| Invocazione | `claude -p` (batch) | Claude Code interattivo |
| Browser | Headless/controllato | Chrome reale con estensione |
| Fix errori | QA+DEV agent separati | Unico agente intelligente |
| Adattabilità | Selettori rigidi | Linguaggio naturale |

## Setup

### 1. Prerequisiti

- OpenClaw installato e configurato
- Chrome con estensione "Claude in Chrome"
- Claude Code connesso all'estensione
- Repository Git accessibile

### 2. Configurazione

```bash
# Copia template configurazione
cp workspace/memory/config.json.template workspace/memory/config.json

# Modifica con i tuoi valori
nano workspace/memory/config.json
```

Configura:
- `repoPath`: path al repository da testare
- `baseURL`: URL frontend (es: http://localhost:8081)
- `apiURL`: URL backend (es: http://localhost:3001)
- `testUsers`: utenti per i test

### 3. Crea specifiche E2E

Nel repository da testare, crea:

```
.claude/e2e-tests/
├── config.json           # Configurazione test
├── E2E-001-login.md      # Test login
├── E2E-002-signup.md     # Test registrazione
└── ...
```

Segui il formato in `docs/BMAD-E2E-TEST-FORMAT.md`

### 4. Avvia OpenClaw

```bash
# Avvia gateway con questo workspace
openclaw start --workspace ./workspace
```

## Uso

### Trigger test

Dal repository da testare:

```bash
git commit --allow-empty -m "fai test"
git push origin main
```

L'orchestrator:
1. Rileva il commit (entro 30 secondi)
2. Crea branch `test-auto-YYYYMMDD-HHMMSS`
3. Esegue test E2E con Chrome
4. Se passano → commit "ok" e (opzionalmente) merge
5. Se falliscono → analizza, corregge, riprova

### Monitoraggio

```bash
# Stato OpenClaw
openclaw status

# Log
tail -f ~/.openclaw/logs/agent.log

# Commit recenti nel repo test
cd /path/to/project && git log --oneline -10
```

## Struttura Workspace

```
workspace/
├── AGENTS.md                 # Regole orchestratore
├── SOUL.md                   # Personalità agente
├── HEARTBEAT.md              # Polling Git
├── USER.md                   # Preferenze utente
├── TOOLS.md                  # Note su tool
├── memory/
│   ├── config.json           # Configurazione
│   ├── processed-commits.json # Commit già testati
│   └── current-test.json     # Test in corso
└── skills/
    ├── e2e-test/
    │   └── SKILL.md          # Skill test E2E
    └── git-monitor/
        └── SKILL.md          # Skill monitor Git

docs/
└── BMAD-E2E-TEST-FORMAT.md   # Guida per scrivere test
```

## Output

Dopo ogni esecuzione:

```
test-results/
├── report.md                 # Report finale
├── screenshots/              # Screenshot (errori)
├── iteration-N.md            # Log per iterazione
└── bugs-found.md             # Bug identificati
```

## Keyword Commit

| Keyword | Chi la usa | Significato |
|---------|------------|-------------|
| `fai test` | Developer | Trigger test |
| `ok` | Orchestrator | Tutti test passati |
| `test falliti` | Orchestrator | Timeout/errori |

## Limitazioni

- Chrome deve essere aperto con estensione attiva
- CAPTCHA non risolvibili automaticamente
- Richiede connettività ai servizi target
- Max 10 iterazioni per default (configurabile)
