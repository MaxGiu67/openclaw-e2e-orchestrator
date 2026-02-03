# BMAD Orchestration System - Documentazione Unificata

**Versione**: 3.0
**Data**: 2026-02-03
**Autore**: Sistema BMAD Auto-Test

---

## Indice

1. [Panoramica Sistema](#1-panoramica-sistema)
2. [Framework BMAD](#2-framework-bmad)
3. [Ralph Loop Pattern](#3-ralph-loop-pattern)
4. [Architettura Orchestrator](#4-architettura-orchestrator)
5. [Agenti AI](#5-agenti-ai)
6. [Flusso Operativo Completo](#6-flusso-operativo-completo)
7. [Configurazione](#7-configurazione)
8. [Struttura File e Directory](#8-struttura-file-e-directory)
9. [Comandi Essenziali](#9-comandi-essenziali)
10. [Troubleshooting](#10-troubleshooting)
11. [Metriche e Costi](#11-metriche-e-costi)

---

## 1. Panoramica Sistema

### 1.1 Cos'e il BMAD Orchestration System

Un sistema CI/CD completamente automatizzato che combina:

| Componente | Ruolo | Tecnologia |
|------------|-------|------------|
| **BMAD Method** | Framework di sviluppo strutturato | Metodologia + Template |
| **Ralph Loop** | Pattern di automazione AI | Bash + Claude CLI |
| **QA Agent** | Creazione e analisi test E2E | Claude Sonnet 4 |
| **Dev Agent** | Fix automatici del codice | Claude Opus 4.5 |
| **Playwright** | Esecuzione test E2E | Node.js |

### 1.2 Diagramma Architetturale

```
+==============================================================================+
|                        BMAD ORCHESTRATION SYSTEM                              |
+==============================================================================+
|                                                                               |
|  +-------------------------+                                                  |
|  |    DEVELOPER            |                                                  |
|  |  commit "fai test"      |                                                  |
|  +----------+--------------+                                                  |
|             |                                                                 |
|             v                                                                 |
|  +----------+--------------+       +----------------------------------+       |
|  |    ORCHESTRATOR         |       |         SERVIZI                  |       |
|  |    (orchestrator.sh)    |       |  +------------+  +------------+  |       |
|  |                         |------>|  | Backend    |  | Frontend   |  |       |
|  |  - Polling Git 30s      |       |  | :3001      |  | :8081      |  |       |
|  |  - Gestione branch      |       |  +------------+  +------------+  |       |
|  |  - Avvio servizi        |       +----------------------------------+       |
|  |  - Loop QA <-> Dev      |                                                  |
|  +----------+--------------+                                                  |
|             |                                                                 |
|             v                                                                 |
|  +----------+-------------------------------------------------------------+   |
|  |                         RALPH LOOP                                      |   |
|  |  +------------------+        +------------------+                       |   |
|  |  |    QA AGENT      |        |    DEV AGENT     |                       |   |
|  |  |  (Sonnet 4)      |        |  (Opus 4.5)      |                       |   |
|  |  |                  |        |                  |                       |   |
|  |  | Fase 1: Specs    |        | Fase 1: Fix     |                       |   |
|  |  | Fase 2: Run Test |        | Fase 2: Verify  |                       |   |
|  |  | Fase 3: bugs.md  |        |                  |                       |   |
|  |  +--------+---------+        +--------+---------+                       |   |
|  |           |                           |                                 |   |
|  |           |     bugs.md ----------->  |                                 |   |
|  |           |  <--------- fixes-applied.md                                |   |
|  |           |                           |                                 |   |
|  |           +---------------------------+                                 |   |
|  |                       |                                                 |   |
|  |                       v                                                 |   |
|  |              Tutti i test passano?                                      |   |
|  |                /            \                                           |   |
|  |              SI              NO                                         |   |
|  |              |               |                                          |   |
|  |              v               v                                          |   |
|  |        Commit "ok"      Continua loop                                   |   |
|  |              |                                                          |   |
|  +----------+---+----------------------------------------------------------+   |
|             |                                                                 |
|             v                                                                 |
|        MERGE SU MAIN                                                          |
|                                                                               |
+===============================================================================+
```

### 1.3 Filosofia

> "Ralph is a Bash loop" - Geoffrey Huntley

Il sistema si basa su tre principi:

1. **Autonomia**: Gli agenti AI lavorano senza intervento umano
2. **Verifica Oggettiva**: Solo i test decidono il successo
3. **Iterazione Continua**: Loop fino a 100% pass o timeout

---

## 2. Framework BMAD

### 2.1 Cos'e BMAD

**BMAD** (Build Measure Analyze Deliver) e un framework di sviluppo software che struttura il processo in fasi chiare con deliverable definiti.

### 2.2 Le 4 Fasi BMAD

```
+--------+     +----------+     +------------+     +--------------+
| PHASE 1|     | PHASE 2  |     | PHASE 3    |     | PHASE 4      |
| Analisi|---->| Planning |---->| Solutioning|---->| Implementation|
+--------+     +----------+     +------------+     +--------------+
    |               |                 |                   |
    v               v                 v                   v
project-brief   prd.md          architecture.md      Codice
market-research ux-design.md    epics-stories.md     Test E2E
```

### 2.3 Agenti BMAD

| Agente | Ruolo | Comando |
|--------|-------|---------|
| Mary (Analyst) | Analisi business | `/analyst` |
| John (PM) | Product requirements | `/pm` |
| Sally (UX) | Design interfaccia | `/ux-designer` |
| Winston (Architect) | Architettura tecnica | `/architect` |
| Amelia (Dev) | Implementazione | `/dev` |
| Bob (SM) | Sprint planning | `/sm` |
| Murat (TEA) | Test architecture | `/tea` |

### 2.4 Deliverable BMAD per E2E Testing

Il sistema usa questi file BMAD come input:

| File | Contenuto | Uso |
|------|-----------|-----|
| `.claude/e2e-tests/E2E-*.md` | Specifiche test E2E | QA Agent crea .spec.ts |
| `.claude/e2e-tests/config.json` | URL, utenti test, timeout | Configurazione Playwright |
| `docs/prd.md` | Requisiti funzionali (FR-*) | Tracciabilita bug |
| `docs/architecture.md` | Pattern architetturali | Guida per fix |

### 2.5 Standard BMAD E2E Spec

Ogni file `E2E-*.md` segue questa struttura:

```markdown
# E2E-NNN: Titolo

## Priorita
CRITICA | ALTA | MEDIA | BASSA

## Precondizioni
- Dipendenze da altri E2E
- Utenti richiesti
- Servizi attivi

## Steps

### Step 1: Titolo
**Azione**: Cosa fare
**Selettore**: CSS/data-testid con alternative
**Verifica**: Assertion attesa

### Step 2: ...

## Acceptance Criteria
- [ ] Criterio 1
- [ ] Criterio 2

## Note per QA Agent
Suggerimenti operativi, edge case, API verification
```

---

## 3. Ralph Loop Pattern

### 3.1 Definizione

**Ralph Loop** (o "Ralph Wiggum Technique") e un pattern di sviluppo autonomo che permette a Claude di lavorare in loop continuo senza intervento umano.

Il nome deriva da Ralph Wiggum dei Simpson - un personaggio persistente che non si arrende mai.

### 3.2 Meccanismo Core

```bash
while [ $ITERATION -lt $MAX_ITERATIONS ]; do
    # 1. Claude lavora sul task
    claude -p "$PROMPT"

    # 2. Esegui test di verifica
    if npm test; then
        # 3. Successo: commit e prossimo task
        git commit -m "ok - test passati"
        # Controlla se ci sono altri task
    else
        # 4. Fallimento: riprova con feedback
        echo "Test falliti, riprovo..."
    fi

    ITERATION=$((ITERATION + 1))
done
```

### 3.3 Stop Hook Pattern

Il cuore di Ralph e lo **Stop Hook** - un meccanismo che verifica oggettivamente il completamento:

```
Claude dice: "Ho finito"
         |
         v
    Stop Hook intercetta
         |
         v
    Esegue: npm test / playwright test
         |
    +----+----+
    |         |
    v         v
Exit 0     Exit 1
  OK      Riprova
```

### 3.4 Vantaggi Ralph Loop

| Vantaggio | Descrizione |
|-----------|-------------|
| Autonomia | Claude lavora mentre dormi |
| Consistenza | Ogni iterazione segue lo stesso processo |
| Qualita | I test devono passare per procedere |
| Efficienza | Nessun tempo perso in attesa umana |
| Tracciabilita | Ogni step e committato in Git |

### 3.5 Risultati Documentati

- Contratto $50K completato con $297 di API costs
- Team Y Combinator: 6+ repository in una notte
- Compilatore di linguaggio in 3 mesi di loop

---

## 4. Architettura Orchestrator

### 4.1 Componenti Sistema

```
+------------------------------------------------------------------+
|                      ORCHESTRATOR SYSTEM                          |
+------------------------------------------------------------------+
|                                                                   |
|  orchestrator.sh                                                  |
|  +-----------------------+                                        |
|  | main_loop()           | <-- Entry point                       |
|  | polling_loop()        | <-- Rileva "fai test"                  |
|  | run_qa_agent()        | <-- 3 fasi QA                          |
|  | run_dev_agent()       | <-- 2 fasi Dev                         |
|  | smart_commit()        | <-- Commit con keyword                 |
|  | check_services_health()| <-- Verifica backend/frontend         |
|  +-----------------------+                                        |
|           |                                                       |
|           v                                                       |
|  run-agent.sh                                                     |
|  +-----------------------+                                        |
|  | run_ralph_subtask()   | <-- Singola chiamata Claude            |
|  | run_ralph_loop()      | <-- Loop con retry                     |
|  | run_playwright_tests()| <-- Esecuzione bash Playwright         |
|  | auto_fix_playwright() | <-- Fix automatici Tier 1/2/3          |
|  +-----------------------+                                        |
|                                                                   |
+------------------------------------------------------------------+
```

### 4.2 State Machine via Commit Messages

Il sistema NON usa database. Lo stato e nei messaggi di commit:

| Keyword | Significato | Azione |
|---------|-------------|--------|
| `"fai test"` | Developer triggera | Orchestrator inizia |
| `"ok"` | Tutti test passano | Merge su main |
| `"bug da risolvere"` | Test falliti | Dev Agent esegue |
| `"test da realizzare"` | Fix applicati | QA Agent ri-esegue |

```
Developer                Orchestrator
    |                         |
    | "fai test" ------------->|
    |                         | crea branch
    |                         | avvia QA Agent
    |                         |
    |                         | "bug da risolvere"
    |                         | avvia Dev Agent
    |                         |
    |                         | "test da realizzare"
    |                         | ri-avvia QA Agent
    |                         |
    |                         | ... loop ...
    |                         |
    |                         | "ok"
    | <----------------------- | merge su main
```

### 4.3 Configurazione Orchestrator

```bash
# orchestrator.sh - Variabili principali
LOOP_TIMEOUT_HOURS=8              # Timeout globale
POLLING_INTERVAL=30               # Secondi tra polling
QA_MODEL=claude-sonnet-4-20250514
DEV_MODEL=claude-opus-4-5-20251101
MAX_TURNS=200                     # Turn per chiamata Claude
PHASE_TIMEOUT=600                 # Timeout fase (secondi)
```

### 4.4 Versione Docker

Per ambienti containerizzati:

```yaml
# docker-compose.yml
services:
  monitor:
    image: bmad-monitor
    volumes:
      - ./projects:/projects
      - ./state:/app/state

  orchestrator:
    image: bmad-orchestrator
    ports:
      - "3456:3456"
    volumes:
      - ./projects:/projects
      - ./logs:/logs
      - ~/.ssh:/root/.ssh:ro

  qa-agent:
    image: bmad-agent
    profiles: ["agents"]

  dev-agent:
    image: bmad-agent
    profiles: ["agents"]
```

---

## 5. Agenti AI

### 5.1 QA Agent (Sonnet 4)

**Ruolo**: Crea test E2E e analizza risultati

**3 Fasi Ralph**:

| Fase | Timeout | Focus | Output |
|------|---------|-------|--------|
| 1 | 600s | Creare file .spec.ts | `tests/e2e/playwright/*.spec.ts` |
| 2 | - | Eseguire Playwright (bash) | playwright-output.txt |
| 3 | 300s | Analizzare fallimenti | `test-results/bugs.md` |

**Stop Hook Fase 1**:
```bash
# Successo se esistono almeno 5 file .spec.ts
test $(ls tests/e2e/playwright/*.spec.ts 2>/dev/null | wc -l) -ge 5
```

**Stop Hook Fase 3**:
```bash
# Successo se bugs.md esiste e ha almeno 10 righe
test -f test-results/bugs.md && test $(wc -l < test-results/bugs.md) -ge 10
```

**Regole Critiche Selettori (React Native Web)**:

```typescript
// SBAGLIATO - Non funziona con React Native Web
page.getByRole('button', { name: 'Salva' })
page.locator('[data-testid="save-button"]')  // su Pressable

// CORRETTO
page.getByText('Salva', { exact: true })
  .or(page.locator('[data-testid="save-button"]'))
```

### 5.2 Dev Agent (Opus 4.5)

**Ruolo**: Legge bugs.md e applica fix al codice applicativo

**2 Fasi Ralph**:

| Fase | Timeout | Focus | Output |
|------|---------|-------|--------|
| 1 | 600s | Applicare fix | File modificati + fixes-applied.md |
| 2 | - | Verificare con Playwright (bash) | Test results |

**Stop Hook Fase 1**:
```bash
# Successo se fixes-applied.md esiste E ci sono file modificati
test -f test-results/fixes-applied.md && \
  test $(git diff --name-only | grep -cv 'test-results') -gt 0
```

**Workflow Dev Agent**:
```
1. Leggi bugs.md
2. Leggi guide fix in .claude/dev-fixes/
3. Leggi architecture.md per pattern
4. Applica fix IN ORDINE DI PRIORITA
5. Crea fixes-applied.md
6. NON eseguire test (lo fa l'orchestrator)
7. NON committare (lo fa l'orchestrator)
```

### 5.3 Parametri Claude CLI

```bash
claude -p \
  --dangerously-skip-permissions \     # Accesso completo al filesystem
  --model $MODEL \                      # Sonnet o Opus
  --max-turns 200 \                     # Limite interazioni
  --verbose \                           # Log dettagliato
  --output-format stream-json \         # Output parsabile
  "$PROMPT"
```

---

## 6. Flusso Operativo Completo

### 6.1 Trigger -> Merge

```
+----------------------------------------------------------------+
|                      FLUSSO COMPLETO                            |
+----------------------------------------------------------------+

GIORNO 0: SETUP BMAD
-----------------------------------------------------------------
1. Installa BMAD: npx bmad-method@alpha install
2. Crea specs E2E: .claude/e2e-tests/E2E-*.md
3. Crea config: .claude/e2e-tests/config.json
4. Crea guide fix: .claude/dev-fixes/FIX-PRIORITY-*.md

GIORNO 1+: ESECUZIONE
-----------------------------------------------------------------

Developer                  Orchestrator              Agenti
    |                           |                       |
    | git commit "fai test"     |                       |
    | git push origin main      |                       |
    |---------------------------->                      |
    |                           |                       |
    |                     Polling rileva                |
    |                           |                       |
    |                     Crea branch test-auto-*       |
    |                           |                       |
    |                     Avvia backend:3001            |
    |                     Avvia frontend:8081           |
    |                           |                       |
    |                     +-----v-----+                 |
    |                     | ITERAZ. 1 |                 |
    |                     +-----------+                 |
    |                           |                       |
    |                     run_qa_agent() -------------> QA Fase 1
    |                           |                       | Crea .spec.ts
    |                           |                       |
    |                           | <-------------------- |
    |                           |                       |
    |                     run_playwright_tests()        |
    |                           | (bash, no Claude)     |
    |                           |                       |
    |                     Tutti passano?                |
    |                       /      \                    |
    |                     SI        NO                  |
    |                     |          |                  |
    |                     |    run_qa_agent() -------> QA Fase 3
    |                     |          |                  | Crea bugs.md
    |                     |          |                  |
    |                     |          | <--------------- |
    |                     |          |                  |
    |                     |    run_dev_agent() ------> Dev Fase 1
    |                     |          |                  | Applica fix
    |                     |          |                  |
    |                     |          | <--------------- |
    |                     |          |                  |
    |                     |    run_playwright_tests()   |
    |                     |          | (verifica fix)   |
    |                     |          |                  |
    |                     |    smart_commit()           |
    |                     |    "test da realizzare"     |
    |                     |          |                  |
    |                     |    +-----v-----+            |
    |                     |    | ITERAZ. 2 |            |
    |                     |    +-----------+            |
    |                     |          |                  |
    |                     |     ... loop ...            |
    |                     |          |                  |
    |                     |    Tutti passano!           |
    |                     |          |                  |
    |                smart_commit()  |                  |
    |                "ok"            |                  |
    |                     |          |                  |
    |                Merge su main   |                  |
    |                     |                             |
    | <-------------------|                             |
    |   Notifica Slack                                  |
```

### 6.2 Iterazione Singola Dettagliata

```
+================================================================+
|                    ITERAZIONE N (Dettaglio)                     |
+================================================================+

1. CHECK SERVICES
   curl http://localhost:3001/health  -> OK
   curl http://localhost:8081         -> OK

2. QA AGENT FASE 1 (Claude Sonnet, 600s, 200 turns)
   +---------------------------------------------------------+
   | Prompt: "Sei QA Agent - FASE 1. Leggi E2E specs,        |
   |          crea file .spec.ts. NON eseguire test."        |
   +---------------------------------------------------------+
   | Stop Hook: ls tests/e2e/playwright/*.spec.ts | wc -l    |
   | Retry: 3 tentativi                                      |
   +---------------------------------------------------------+

3. QA AGENT FASE 2 (Bash, no Claude)
   +---------------------------------------------------------+
   | npx playwright test tests/e2e/playwright/               |
   |   --config=playwright.config.bmad.ts                    |
   |   --reporter=list                                       |
   +---------------------------------------------------------+
   | Output: test-results/playwright-output.txt              |
   | Parse: TESTS_PASSED, TESTS_FAILED, TESTS_TOTAL          |
   +---------------------------------------------------------+

   Se TESTS_FAILED == 0:
     -> smart_commit("ok - tutti i test BMAD passati")
     -> FINE LOOP

   Se TESTS_FAILED > 0:
     -> Vai a Fase 3

4. AUTO-FIX PLAYWRIGHT (3 Tier)
   +---------------------------------------------------------+
   | Tier 1 (Bash): Fix selettori comuni                     |
   |   - getByRole('button') -> getByText()                  |
   |   - testID su Pressable -> getByText + fallback         |
   +---------------------------------------------------------+
   | Tier 2 (Haiku): Analisi DOM snapshots                   |
   |   - Claude 3.5 Haiku (10 turns, 120s)                   |
   |   - Legge HTML, suggerisce selettori                    |
   +---------------------------------------------------------+
   | Tier 3 (Sonnet): Riscrittura completa helper            |
   |   - Se Tier 1+2 falliscono                              |
   |   - Riscrive helpers/auth.ts da zero                    |
   +---------------------------------------------------------+

5. QA AGENT FASE 3 (Claude Sonnet, 300s, 200 turns)
   +---------------------------------------------------------+
   | Prompt: "Ecco output test: [PLAYWRIGHT OUTPUT].         |
   |          Crea test-results/bugs.md strutturato.         |
   |          NON modificare codice. NON committare."        |
   +---------------------------------------------------------+
   | Stop Hook: test -f bugs.md && wc -l >= 10               |
   +---------------------------------------------------------+

6. SMART COMMIT QA
   git add -A
   git commit -m "bug da risolvere - N test BMAD falliti (iterazione X)"
   git push origin $BRANCH

7. DEV AGENT FASE 1 (Claude Opus, 600s, 200 turns)
   +---------------------------------------------------------+
   | Prompt: "Leggi bugs.md. Leggi guide in .claude/dev-fixes|
   |          Applica fix al codice. Crea fixes-applied.md.  |
   |          NON committare. NON eseguire test."            |
   +---------------------------------------------------------+
   | Stop Hook: fixes-applied.md exists && git diff != 0     |
   | Retry: 2 tentativi                                      |
   +---------------------------------------------------------+

8. DEV AGENT FASE 2 (Bash, no Claude)
   +---------------------------------------------------------+
   | npx playwright test tests/e2e/playwright/               |
   | Verifica se i fix hanno risolto i bug                   |
   +---------------------------------------------------------+

9. SMART COMMIT DEV
   git add -A
   git commit -m "test da realizzare - Dev agent iter X"
   git push origin $BRANCH

10. TORNA A STEP 1 (prossima iterazione)
```

---

## 7. Configurazione

### 7.1 File .env Server

```bash
# server/.env
DATABASE_URL=postgresql://user:pass@localhost:5432/db
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-jwt-secret

# CRITICO per test E2E
DEV_OTP_CODE=123456

# Twilio (opzionale se usi prefisso +39000)
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_FROM_NUMBER=...
```

### 7.2 Numeri Test

| Numero | Ruolo | OTP |
|--------|-------|-----|
| +390001000001 | OWNER | 123456 |
| +390001000002 | ADMIN | 123456 |
| +390001000003 | COLLABORATOR | 123456 |
| +390001000004 | COLLABORATOR | 123456 |
| +390001000005 | PLAYER | 123456 |
| +390001999999 | (non registrato) | - |

**Prefisso `+39000*`**: Attiva OTP fisso, nessun SMS inviato.

### 7.3 config.json E2E

```json
{
  "baseURL": "http://localhost:8081",
  "apiURL": "http://localhost:3001",
  "testUsers": {
    "owner": { "phone": "+390001000001", "otp": "123456", "role": "OWNER" },
    "admin": { "phone": "+390001000002", "otp": "123456", "role": "ADMIN" },
    "coach": { "phone": "+390001000003", "otp": "123456", "role": "COLLABORATOR" }
  },
  "playwrightDir": "tests/e2e/playwright",
  "testTimeout": 60000,
  "navigationTimeout": 30000
}
```

### 7.4 Override per Repository

File `.claude/test-auto-config.md`:

```markdown
# Test Auto Config

## Trigger Keywords
- trigger: "fai test"
- success: "ok"
- failure: "bug da risolvere"
- dev_done: "test da realizzare"

## Models
- qa_model: claude-sonnet-4-20250514
- dev_model: claude-opus-4-5-20251101

## Limits
- max_iterations: 10
- agent_timeout: 900
- loop_timeout_hours: 8
```

---

## 8. Struttura File e Directory

### 8.1 Progetto Target

```
progetto/
|
+-- .claude/
|   +-- e2e-tests/              # Specifiche E2E BMAD
|   |   +-- E2E-001-registrazione.md
|   |   +-- E2E-002-login.md
|   |   +-- E2E-003-inviti.md
|   |   +-- ...
|   |   +-- config.json         # Configurazione test
|   |
|   +-- dev-fixes/              # Guide fix per Dev Agent
|   |   +-- README.md
|   |   +-- FIX-PRIORITY-001-AUTH-FLOW.md
|   |   +-- FIX-PRIORITY-002-ADMIN-NAVIGATION.md
|   |   +-- FIX-PRIORITY-003-MISC-ROBUSTNESS.md
|   |
|   +-- test-auto-config.md     # Override configurazione
|
+-- tests/e2e/playwright/       # Test generati da QA Agent
|   +-- E2E-001-registrazione.spec.ts
|   +-- E2E-002-login-telefono.spec.ts
|   +-- ...
|   +-- helpers/
|       +-- auth.ts             # Helper login centralizzato
|       +-- selectors.ts        # Selettori comuni
|
+-- test-results/               # Output test
|   +-- bugs.md                 # Bug report da QA Agent
|   +-- fixes-applied.md        # Report fix da Dev Agent
|   +-- playwright-output.txt   # Log Playwright
|   +-- loop-report-*.md        # Report finale loop
|
+-- docs/
|   +-- prd.md                  # Product Requirements (BMAD)
|   +-- architecture.md         # Architettura (BMAD)
|
+-- app/                        # Frontend (Expo/React Native)
+-- server/                     # Backend (Fastify/Prisma)
```

### 8.2 Orchestrator

```
Folder_DEV_agent/
|
+-- orchestrator.sh             # Script principale
+-- .orchestrator-state.json    # Stato persistente (lastCommit)
|
+-- agents/
|   +-- bmad-qa/
|   |   +-- CLAUDE.md           # Istruzioni QA Agent
|   +-- bmad-dev/
|       +-- CLAUDE.md           # Istruzioni Dev Agent
|
+-- logs/
    +-- YYYYMMDD-HHMMSS/        # Directory per run
        +-- orchestrator-ralph.log
        +-- server-output.log
        +-- frontend-output.log
        +-- *-phase1-iter*.log   # Log QA Fase 1
        +-- *-phase3-iter*.log   # Log QA Fase 3
        +-- *-dev-phase1-iter*.log # Log Dev Fase 1
```

### 8.3 Docker (alternativo)

```
docker/
|
+-- docker-compose.yml          # Servizi containerizzati
+-- .env                        # Credenziali
|
+-- monitor/
|   +-- Dockerfile.monitor
|   +-- polling-monitor.js
|
+-- orchestrator/
|   +-- Dockerfile.orchestrator
|   +-- orchestrator-server.js
|
+-- scripts/
|   +-- run-agent.sh
|   +-- agent-entrypoint.sh
|
+-- agents/
|   +-- bmad-qa/CLAUDE.md
|   +-- bmad-dev/CLAUDE.md
|
+-- config/
    +-- repos.json              # Repository da monitorare
```

---

## 9. Comandi Essenziali

### 9.1 Avvio Sistema

```bash
# Locale con tmux
tmux new-session -d -s ralph \
  "cd /path/to/Folder_DEV_agent && LOOP_TIMEOUT_HOURS=8 \
   bash orchestrator.sh /path/to/progetto 30"

# Monitora
tmux attach -t ralph

# Esci senza killare
Ctrl+B, D

# Docker
docker-compose up -d
```

### 9.2 Trigger Manuale

```bash
cd /path/to/progetto
git commit --allow-empty -m "fai test"
git push origin main
```

### 9.3 Monitoraggio

```bash
# Log orchestrator
tail -f /path/to/logs/*/orchestrator-ralph.log

# Stato servizi
curl http://localhost:3001/health
curl http://localhost:8081

# Ultimo bugs.md
cat test-results/bugs.md

# Commit recenti
git log --oneline -10
```

### 9.4 Stop Sistema

```bash
# Kill orchestrator
pkill -f orchestrator.sh

# Kill agenti
pkill -f "claude.*sonnet\|claude.*opus"

# Kill servizi
pkill -f "node.*server"
pkill -f "expo.*start"

# Kill tmux
tmux kill-session -t ralph

# Docker
docker-compose down
```

### 9.5 Comandi BMAD

```bash
# In Claude Code
/analyst          # Mary - Business Analyst
/pm               # John - Product Manager
/ux-designer      # Sally - UX Designer
/architect        # Winston - System Architect
/dev              # Amelia - Developer
/sm               # Bob - Scrum Master
/tea              # Murat - Test Architect

/bmad-help        # Lista comandi
```

---

## 10. Troubleshooting

### 10.1 Orchestrator non parte

```bash
# Verifica script esiste
ls -la orchestrator.sh

# Verifica permessi
chmod +x orchestrator.sh

# Verifica Claude CLI
claude --version

# Verifica Git
git config user.name
git config user.email
```

### 10.2 Loop si blocca

```bash
# Verifica processi
ps aux | grep "claude\|orchestrator"

# Verifica tmux
tmux list-sessions

# Kill e rilancia
pkill -f orchestrator.sh
# poi riavvia
```

### 10.3 Test sempre falliscono

1. Verifica `DEV_OTP_CODE=123456` in server/.env
2. Verifica servizi:
   ```bash
   curl http://localhost:3001/health
   curl http://localhost:8081
   ```
3. Controlla bugs.md per errori specifici
4. Verifica selettori React Native Web (getByText, non getByRole)

### 10.4 Dev Agent non fixa

1. Controlla log: `tail -100 logs/*/dev-phase1*.log`
2. Verifica fixes-applied.md esiste
3. Verifica git diff mostra modifiche
4. Controlla che legga le guide fix (.claude/dev-fixes/)

### 10.5 Timeout frequenti

```bash
# Aumenta timeout in orchestrator.sh
PHASE_TIMEOUT=900  # da 600 a 900

# Aumenta max turns
MAX_TURNS=300  # da 200 a 300
```

### 10.6 Errori selettori Playwright

```typescript
// Problema: getByRole non trova pulsanti RN Web
// Soluzione: usa getByText con fallback

// PRIMA (non funziona)
page.getByRole('button', { name: 'Salva' })

// DOPO (funziona)
page.getByText('Salva', { exact: true })
  .or(page.locator('[data-testid="save-button"]'))
```

---

## 11. Metriche e Costi

### 11.1 Costi Tipici

| Modello | Costo/1M token | Uso tipico/ora |
|---------|----------------|----------------|
| Sonnet 4 | $3 input, $15 output | ~$10/ora |
| Opus 4.5 | $15 input, $75 output | ~$50/ora |
| Haiku 3.5 | $0.25 input, $1.25 output | ~$1/ora |

**Stima per run 8h**:
- QA (Sonnet): ~$80
- Dev (Opus): ~$200
- Auto-fix (Haiku): ~$8
- **Totale**: ~$290

### 11.2 Metriche Esempio

**Run 8** (2026-02-03):
- Durata: 8h (timeout)
- Iterazioni: 4
- Test passati: 10 -> 11 (max)
- Test falliti: 46
- Pass rate: 17%

**Bug principali**:
1. Auth flow (redirect + JWT) - 70% dei fallimenti
2. Menu admin mancante - 20%
3. Errori non mostrati - 10%

### 11.3 Budget Consigliato

| Scenario | Budget | Max Iterations |
|----------|--------|----------------|
| Bug fix piccoli | $50 | 10 |
| Feature media | $200 | 30 |
| Epic completa | $500 | 50 |
| Refactor grande | $1000+ | 100 |

---

## Appendice A: Link Utili

| Risorsa | Link |
|---------|------|
| BMAD Method | https://github.com/bmad-code-org/BMAD-METHOD |
| Claude Code | https://github.com/anthropics/claude-code |
| Ralph Pattern | https://awesomeclaude.ai/ralph-wiggum |
| Playwright | https://playwright.dev |

---

## Appendice B: Changelog

| Versione | Data | Modifiche |
|----------|------|-----------|
| 3.0 | 2026-02-03 | Documento unificato, integrazione BMAD completa |
| 2.0 | 2026-02-01 | Aggiunta guide fix, tier auto-fix |
| 1.0 | 2026-01-24 | Prima versione Ralph Loop |

---

*Documento generato per BMAD Orchestration System v3.0*
