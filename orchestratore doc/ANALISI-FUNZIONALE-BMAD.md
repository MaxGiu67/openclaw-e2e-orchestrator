# Analisi Funzionale - BMAD Auto-Test System (Locale)

**Versione**: 1.0
**Data**: 2026-01-31
**Sistema**: BMAD Test Loop Locale (Ollama + Cloud)

---

## 1. Panoramica del Sistema

Il BMAD Auto-Test System e un sistema CI/CD autonomo che esegue test E2E Playwright e corregge automaticamente i bug tramite un loop tra due agenti AI. Quando uno sviluppatore pusha un commit con "fai test" su `main`, il sistema:

1. Crea un **branch separato** (`test-auto-*`)
2. Lancia un **QA Agent** che scrive ed esegue test
3. Se ci sono bug, lancia un **Dev Agent** che li corregge
4. Ripete fino a quando tutti i test passano o si raggiunge il limite di iterazioni
5. Se successo, fa il **merge automatico** su `main`

### Componenti

```
┌─────────────────────────────────────────────────────────────────┐
│                    MACCHINA LOCALE                               │
│                                                                  │
│  ┌──────────────┐     ┌───────────────┐     ┌───────────────┐   │
│  │ start-loop.sh│────►│orchestrator.sh│────►│ Claude CLI    │   │
│  │ (Monitor)    │     │ (Loop)        │     │ --print       │   │
│  └──────────────┘     └───────┬───────┘     └───────────────┘   │
│                               │                                  │
│                   ┌───────────┴───────────┐                      │
│                   │                       │                      │
│            ┌──────┴──────┐         ┌──────┴──────┐               │
│            │  QA Agent   │         │  Dev Agent  │               │
│            │  Ollama     │         │  Cloud API  │               │
│            │  qwen2.5-   │         │  Opus 4.5   │               │
│            │  coder:32b  │         │             │               │
│            └─────────────┘         └─────────────┘               │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Ollama       │  │ Backend      │  │ Frontend     │           │
│  │ localhost:   │  │ localhost:   │  │ localhost:   │           │
│  │ 11434        │  │ 3001         │  │ 8081         │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
└─────────────────────────────────────────────────────────────────┘
         │                                       │
         │              Git (origin)             │
         └──────────────────┬────────────────────┘
                            │
                    ┌───────┴───────┐
                    │   GitHub      │
                    │   origin/main │
                    └───────────────┘
```

---

## 2. Componente: Monitor (`start-loop.sh`)

### Ruolo
Equivalente locale di `docker/monitor/polling-monitor.js`. Gira in foreground (o in tmux) e fa polling continuo su `origin/main`.

### Flusso Operativo

```
AVVIO
  │
  ├─ Verifica prerequisiti (Claude CLI, Ollama, API key, repo, agent files)
  ├─ Carica config BMAD da .claude/test-auto-config.md (keyword override)
  ├─ Carica stato da .monitor-state.json (ultimo commit processato)
  │
  ▼
LOOP INFINITO (ogni 30 secondi)
  │
  ├─ git fetch origin
  ├─ Legge HEAD di origin/main
  │
  ├─ Stesso commit di prima? → skip, sleep 30s
  │
  ├─ Nuovo commit rilevato
  │   │
  │   ├─ E' un commit del loop? ("ok", "bug da risolvere", "test da realizzare")
  │   │   └─ SI → Ignora, salva stato, sleep 30s
  │   │
  │   ├─ Contiene "fai test"?
  │   │   ├─ SI → TRIGGER!
  │   │   │   ├─ git pull origin main (aggiorna locale)
  │   │   │   ├─ Lancia orchestrator.sh (BLOCKING - aspetta che finisca)
  │   │   │   ├─ Aggiorna stato con HEAD post-loop
  │   │   │   └─ Torna in ascolto
  │   │   │
  │   │   └─ NO → Log "commit senza trigger", salva stato, sleep 30s
  │   │
  └───┘
```

### Persistenza Stato

File: `.monitor-state.json`

```json
{
  "last_commit": "abc1234...",
  "last_message": "fai test - aggiunta feature X",
  "last_check": "2026-01-31T22:00:00Z"
}
```

Serve a evitare di ri-processare lo stesso commit dopo un riavvio del monitor.

### Keyword di Trigger

| Keyword | Significato | Azione Monitor |
|---------|-------------|----------------|
| `"fai test"` | Developer vuole test | Lancia orchestrator |
| `"ok"` | QA: test passano | Ignora (commit del loop) |
| `"bug da risolvere"` | QA: test falliti | Ignora (commit del loop) |
| `"test da realizzare"` | Dev: fix applicati | Ignora (commit del loop) |

Le keyword possono essere personalizzate via `.claude/test-auto-config.md` nel repository.

---

## 3. Componente: Orchestrator (`orchestrator.sh`)

### Ruolo
Equivalente locale di `docker/orchestrator/orchestrator-server.js`. Gestisce l'intero ciclo di vita del loop test/fix su un branch separato.

### Flusso Operativo Completo

```
CHIAMATO DA start-loop.sh con: ./orchestrator.sh $PROJECT_PATH $MAX_ITERATIONS
  │
  ▼
FASE 1: SETUP
  │
  ├─ Verifica prerequisiti:
  │   ├─ Claude Code CLI installato?
  │   ├─ Ollama raggiungibile su :11434?
  │   ├─ Modello qwen2.5-coder:32b disponibile?
  │   ├─ ANTHROPIC_API_KEY impostata? (per Dev Agent cloud)
  │   └─ File agenti .md esistono?
  │
  ├─ Gestione Branch:
  │   ├─ git fetch origin
  │   ├─ git checkout main && git pull origin main
  │   ├─ git checkout -b test-auto-YYYYMMDD-HHMMSS
  │   └─ git push -u origin test-auto-YYYYMMDD-HHMMSS    ← NUOVO
  │
  ├─ Crea directory: test-results/, test-results/playwright/screenshots/
  ├─ Inizializza metriche in test-results/metrics.json
  │
  ├─ Avvia Servizi:
  │   ├─ Kill processi residui su porte 3001 e 8081
  │   ├─ cd server/ → npm install → npm run dev (porta 3001)
  │   ├─ cd app/ → npm install → npx expo start --web (porta 8081)
  │   ├─ Attendi backend disponibile (max 90 tentativi x 2s)
  │   └─ Attendi frontend disponibile (max 120 tentativi x 2s)
  │
  ▼
FASE 2: LOOP PRINCIPALE
  │
  │  iterazione = 1, stato = "qa"
  │
  ▼
  ┌─────────────────────────────────────────────────────┐
  │                                                     │
  │  stato == "qa"?                                     │
  │  │                                                  │
  │  ├─ pull_branch()  ← sincronizza con origin         │
  │  ├─ Imposta env Ollama (ANTHROPIC_BASE_URL, etc.)   │
  │  ├─ Esegui: claude --print --model qwen2.5-coder:32b│
  │  │          con CLAUDE-QA-AGENT.md come prompt      │
  │  ├─ Ripristina env Cloud                            │
  │  ├─ Registra metriche (durata, exit code, test)     │
  │  ├─ sleep 5 + pull_branch()                         │
  │  ├─ Leggi ultimo commit message                     │
  │  │                                                  │
  │  ├─ "ok"?                                           │
  │  │   └─ SUCCESSO!                                   │
  │  │      ├─ Finalizza metriche                       │
  │  │      ├─ Genera report                            │
  │  │      ├─ merge_to_main()  ← NUOVO                 │
  │  │      │   ├─ git checkout main                    │
  │  │      │   ├─ git pull origin main                 │
  │  │      │   ├─ git merge test-auto-* --no-ff        │
  │  │      │   ├─ git push origin main                 │
  │  │      │   ├─ git branch -d test-auto-*            │
  │  │      │   └─ git push origin --delete test-auto-* │
  │  │      └─ FINE (exit 0)                            │
  │  │                                                  │
  │  ├─ "bug da risolvere"?                             │
  │  │   └─ stato = "dev", sleep 10                     │
  │  │                                                  │
  │  └─ altro? → stato = "dev" (prova comunque)         │
  │                                                     │
  │  stato == "dev"?                                    │
  │  │                                                  │
  │  ├─ pull_branch()  ← sincronizza con origin         │
  │  ├─ Imposta env Cloud (ANTHROPIC_API_KEY reale)     │
  │  ├─ Esegui: claude --print --model opus-4.5         │
  │  │          con claude.md come prompt               │
  │  ├─ Registra metriche                               │
  │  ├─ sleep 5 + pull_branch()                         │
  │  ├─ stato = "qa"                                    │
  │  ├─ iterazione++                                    │
  │  └─ sleep 10                                        │
  │                                                     │
  │  iterazione > MAX? → STOP                           │
  └─────────────────────────────────────────────────────┘
  │
  ▼
FASE 3: CLEANUP (trap EXIT)
  │
  ├─ Kill server backend (PID)
  ├─ Kill frontend (PID)
  └─ Kill processi su porte 3001 e 8081
```

### Switch Ambiente QA/Dev

L'orchestrator alterna due ambienti completamente diversi per i due agenti:

| Variabile | QA Agent (Ollama) | Dev Agent (Cloud) |
|-----------|-------------------|-------------------|
| `ANTHROPIC_BASE_URL` | `http://localhost:11434` | _(non impostata)_ |
| `ANTHROPIC_API_KEY` | `"ollama"` | `sk-ant-...` (reale) |
| `ANTHROPIC_AUTH_TOKEN` | `"ollama"` | _(non impostata)_ |
| Modello | `qwen2.5-coder:32b` | `claude-opus-4-5-20250514` |
| Costo | 0 (locale) | Pay-per-use Anthropic API |

### Gestione Branch (come Docker)

```
main ─────────────────────────────────────────────────────── main
  │                                                           ▲
  │  "fai test"                                               │ merge --no-ff
  │                                                           │
  └──► test-auto-20260131-221500 ──QA──DEV──QA──DEV──QA──"ok"┘
                                   │    │    │    │    │
                                   ▼    ▼    ▼    ▼    ▼
                               commit commit commit commit commit
                               push   push   push   push   push
```

Il branch `test-auto-*`:
1. **Viene creato** da `main` aggiornato
2. **Viene pushato** su origin subito (cosi e visibile su GitHub)
3. Gli **agent lavorano** solo su questo branch
4. Ogni agent fa **commit + push** sul branch
5. A **successo**: merge automatico su `main`, branch cancellato
6. A **fallimento** (max iter): branch resta su origin per analisi

---

## 4. Componente: QA Agent (`CLAUDE-QA-AGENT.md`)

### Ruolo
Scrive ed esegue test E2E Playwright basandosi sulle specifiche BMAD. Gira su Ollama locale.

### Infrastruttura
- **Modello**: `qwen2.5-coder:32b` (19GB, locale via Ollama)
- **Invocazione**: `claude --print --model qwen2.5-coder:32b --dangerously-skip-permissions --max-turns 50`
- **Costo**: Zero (esecuzione locale)

### Workflow Dettagliato

```
QA AGENT AVVIATO
  │
  ▼
Step 1: PREPARAZIONE
  ├─ cd [PROJECT_PATH]
  ├─ git checkout [BRANCH_NAME]
  ├─ git pull origin [BRANCH_NAME]
  │
  ▼
Step 2: CARICA CONFIGURAZIONE (sorgente di verita)
  ├─ Legge .claude/e2e-tests/config.json
  │   ├─ testUsers: owner, admin, coach, coach2, parent, etc.
  │   ├─ organizations: roma, milano, freelance
  │   ├─ baseURL: http://localhost:8081
  │   ├─ apiURL: http://localhost:3001/api
  │   ├─ playwrightDir: tests/e2e/playwright
  │   ├─ testTimeout: 60000
  │   └─ navigationTimeout: 30000
  │
  ▼
Step 3: LEGGE SPECIFICHE E2E DAL GIT
  ├─ Legge tutti i file .claude/e2e-tests/E2E-*.md
  │   ├─ E2E-001-registrazione-organizzazione.md
  │   ├─ E2E-002-login-telefono.md
  │   ├─ E2E-003-inviti-collaboratori.md
  │   ├─ ...fino a E2E-012
  │
  │  Ogni spec segue il formato BMAD:
  │   ├─ # E2E-NNN: Titolo
  │   ├─ ## Priorita → CRITICA | ALTA | MEDIA | BASSA
  │   ├─ ## Precondizioni → dipendenze, utenti, servizi
  │   ├─ ## Steps → sequenza numerata
  │   │   ├─ ### Step N: Titolo
  │   │   ├─ **Azione**: cosa fare
  │   │   ├─ **Selettore**: suggerimenti CSS/data-testid
  │   │   └─ **Verifica**: assertion da controllare
  │   ├─ ## Acceptance Criteria → checklist
  │   └─ ## Note per QA Agent → suggerimenti operativi
  │
  ▼
Step 4: VERIFICA PLAYWRIGHT INSTALLATO
  ├─ npx playwright --version
  ├─ Se manca: npm init -y && npm install @playwright/test
  ├─ npx playwright install chromium
  ├─ Verifica/crea playwright.config.ts
  │
  ▼
Step 5: SCRIVE TEST PLAYWRIGHT
  │
  │  Per ogni spec E2E-*.md:
  │  ├─ Crea/aggiorna file tests/e2e/playwright/E2E-NNN-*.spec.ts
  │  ├─ Importa config.json per URL, utenti, timeout
  │  ├─ Mappa ogni Step della spec a un test():
  │  │   ├─ Azione → page.click(), page.fill(), page.goto()
  │  │   ├─ Selettore → data-testid preferito, fallback CSS/XPath
  │  │   └─ Verifica → expect().toBeVisible(), toHaveText(), etc.
  │  ├─ Login con OTP bypass (123456 per tutti gli utenti test)
  │  └─ Screenshot su failure
  │
  ▼
Step 6: ESEGUE TEST
  ├─ npx playwright test --reporter=list
  ├─ Cattura output (passati/falliti)
  │
  ▼
Step 7: ANALISI RISULTATI
  │
  ├─ TUTTI PASSANO?
  │   ├─ git add -A
  │   ├─ git commit -m "ok - tutti i N test E2E BMAD passano"
  │   ├─ git push origin [BRANCH_NAME]
  │   └─ FINE
  │
  └─ CI SONO FALLIMENTI?
      ├─ Genera test-results/bugs.md con formato strutturato:
      │   ├─ BUG-001: Titolo
      │   │   ├─ File da modificare
      │   │   ├─ Righe specifiche
      │   │   ├─ Codice attuale (problematico)
      │   │   ├─ Codice corretto (fix suggerito)
      │   │   ├─ Requisito BMAD violato
      │   │   └─ Pattern architetturale coinvolto
      │   ├─ BUG-002: ...
      │   └─ ...
      ├─ git add -A
      ├─ git commit -m "bug da risolvere - N bug trovati in E2E BMAD"
      ├─ git push origin [BRANCH_NAME]
      └─ FINE
```

### Output del QA Agent

| File | Quando | Contenuto |
|------|--------|-----------|
| `tests/e2e/playwright/*.spec.ts` | Sempre | Test Playwright generati dalle spec BMAD |
| `test-results/bugs.md` | Se test falliscono | Bug report strutturato per Dev Agent |
| Commit `"ok"` | Se test passano | Segnale di successo al loop |
| Commit `"bug da risolvere"` | Se test falliscono | Segnale per attivare Dev Agent |

---

## 5. Componente: Dev Agent (`claude.md`)

### Ruolo
Legge i bug report del QA Agent e implementa fix concreti rispettando l'architettura BMAD. Gira su Anthropic Cloud.

### Infrastruttura
- **Modello**: `claude-opus-4-5-20250514` (Opus 4.5, cloud)
- **Invocazione**: `claude --print --model claude-opus-4-5-20250514 --dangerously-skip-permissions --max-turns 50`
- **Costo**: Pay-per-use API Anthropic

### Workflow Dettagliato

```
DEV AGENT AVVIATO (solo se QA ha committato "bug da risolvere")
  │
  ▼
Step 1: PREPARAZIONE
  ├─ cd [PROJECT_PATH]
  ├─ git checkout [BRANCH_NAME]
  ├─ git pull origin [BRANCH_NAME]
  │
  ▼
Step 2: CARICA CONTESTO BMAD (CRITICO)
  ├─ Legge docs/architecture.md (OBBLIGATORIO prima di qualsiasi modifica)
  │   ├─ Pattern architetturali obbligatori
  │   ├─ Convenzioni di naming
  │   ├─ Stack tecnologico
  │   └─ ADR (Architecture Decision Records)
  ├─ Legge docs/PRD.md (prime 150 righe, per contesto requisiti)
  └─ Legge .claude/test-auto-config.md
  │
  ▼
Step 3: LEGGE BUG REPORT
  ├─ Legge test-results/bugs.md (generato dal QA Agent)
  ├─ Analizza:
  │   ├─ Numero di bug da fixare
  │   ├─ Ordine di priorita (BUG-001 prima, BUG-002 poi, etc.)
  │   ├─ Requisiti BMAD violati
  │   ├─ Fix suggeriti dal QA Agent
  │   └─ Pattern architetturali coinvolti
  │
  ▼
Step 4: IMPLEMENTA FIX (per ogni bug, in ordine di priorita)
  │
  │  Per ogni BUG-NNN:
  │  ├─ 4.1 Legge il file sorgente indicato
  │  ├─ 4.2 Verifica il fix suggerito:
  │  │   ├─ E' coerente con architecture.md?
  │  │   ├─ Viola altri pattern?
  │  │   └─ Introduce regressioni?
  │  ├─ 4.3 Applica il fix:
  │  │   ├─ Se suggerimento corretto → applica come indicato
  │  │   └─ Se suggerimento errato/incompleto:
  │  │       ├─ Analizza il problema autonomamente
  │  │       ├─ Propone soluzione alternativa
  │  │       └─ DOCUMENTA perche ha scelto diversamente
  │  ├─ 4.4 Verifica sintassi:
  │  │   ├─ npm run lint --fix
  │  │   ├─ npm run typecheck
  │  │   └─ npm run build --dry-run
  │  └─ 4.5 Test locale rapido (opzionale):
  │      └─ npx playwright test --grep "[nome test]"
  │
  ▼
Step 5: DOCUMENTA FIX
  ├─ Genera test-results/fixes-applied.md:
  │   ├─ Sommario (tabella bug/stato/note)
  │   ├─ Per ogni fix:
  │   │   ├─ Requisito BMAD coinvolto
  │   │   ├─ File e righe modificate
  │   │   ├─ Descrizione della modifica
  │   │   ├─ Codice modificato
  │   │   ├─ Pattern architetturale rispettato
  │   │   └─ Verifiche effettuate
  │   ├─ Decisioni prese (se diverso dal suggerito)
  │   ├─ Potenziali problemi identificati
  │   └─ Suggerimenti per il QA Agent
  │
  ▼
Step 6: COMMIT E PUSH
  ├─ git add -A
  ├─ git commit -m "test da realizzare - N fix BMAD applicati"
  ├─ git push origin [BRANCH_NAME]
  └─ FINE (l'orchestrator rilancera il QA Agent)
```

### Casi Speciali Gestiti

| Caso | Comportamento |
|------|---------------|
| Fix suggerito errato | Analizza autonomamente, propone alternativa, documenta il perche |
| Fix richiede cambio architetturale | Implementa fix temporaneo, NON modifica architecture.md, documenta |
| Bug impossibile da fixare | Non inventa fix farlocchi, documenta il motivo, continua con gli altri |
| Conflitto tra fix | Priorita al bug piu importante, documenta il conflitto |

### Regole Inviolabili del Dev Agent

**DEVE**:
- Leggere architecture.md PRIMA di modificare codice
- Rispettare TUTTI i pattern architetturali
- Documentare OGNI fix in fixes-applied.md
- Usare ESATTAMENTE "test da realizzare" nel commit
- Pushare sempre alla fine

**NON DEVE**:
- Chiedere conferma (e autonomo)
- Fermarsi a meta workflow
- Modificare file non correlati ai bug
- Cambiare pattern architetturali
- Modificare docs/architecture.md o docs/PRD.md

---

## 6. Macchina a Stati (State Machine)

Il loop e guidato interamente dai **commit message** — nessun database, nessun file di stato esterno per il loop stesso.

```
                    ┌──────────────────────────────────────────────────────────┐
                    │                                                          │
                    │                    Developer push                        │
                    │                    "fai test"                            │
                    │                        │                                 │
                    │                        ▼                                 │
                    │              ┌──────────────────┐                        │
                    │              │   MONITOR RILEVA  │                        │
                    │              │   TRIGGER         │                        │
                    │              └────────┬─────────┘                        │
                    │                       │                                  │
                    │                       ▼                                  │
                    │              ┌──────────────────┐                        │
                    │              │  CREA BRANCH     │                        │
                    │              │  test-auto-*     │                        │
                    │              └────────┬─────────┘                        │
                    │                       │                                  │
                    │                       ▼                                  │
                    │   ┌───────────────────────────────────┐                  │
                    │   │                                   │                  │
 ┌──────────────────┤   │         QA AGENT ESEGUE           │                  │
 │                  │   │         TEST PLAYWRIGHT            │                  │
 │  "test da        │   │                                   │                  │
 │   realizzare"    │   └──────────────┬────────────────────┘                  │
 │  (Dev ha fixato) │                  │                                       │
 │                  │          ┌───────┴───────┐                               │
 │                  │          │               │                               │
 │                  │   commit "ok"    commit "bug                             │
 │                  │          │        da risolvere"                           │
 │                  │          │               │                               │
 │                  │          ▼               ▼                               │
 │                  │   ┌────────────┐  ┌────────────────────┐                 │
 │                  │   │  MERGE     │  │   DEV AGENT LEGGE  │                 │
 │                  │   │  → main    │  │   bugs.md E FIXA   │                 │
 │                  │   │  SUCCESSO  │  │                    │                 │
 │                  │   └────────────┘  └─────────┬──────────┘                 │
 │                  │                             │                            │
 │                  │                      commit "test                        │
 │                  │                       da realizzare"                     │
 │                  │                             │                            │
 │                  └─────────────────────────────┘                            │
 │                                                                             │
 │   Se iterazione > MAX_ITERATIONS → STOP con report, branch resta           │
 └─────────────────────────────────────────────────────────────────────────────┘
```

### Transizioni di Stato

| Stato Corrente | Commit Message | Stato Successivo | Chi Agisce |
|----------------|----------------|------------------|------------|
| Inizio | `"fai test"` | QA Agent | Monitor → Orchestrator |
| QA eseguito | `"ok"` | FINE (merge) | Orchestrator |
| QA eseguito | `"bug da risolvere"` | Dev Agent | Orchestrator |
| Dev eseguito | `"test da realizzare"` | QA Agent | Orchestrator |
| Qualsiasi | iterazione > max | FINE (report) | Orchestrator |

---

## 7. Gestione Branch in Dettaglio

### Creazione (setup in orchestrator.sh)

```bash
git fetch origin
git checkout main
git pull origin main --ff-only
git checkout -b test-auto-20260131-221500
git push -u origin test-auto-20260131-221500
```

Il branch viene creato da `main` aggiornato e **immediatamente pushato** su origin. Questo e necessario perche gli agent fanno `git push origin [BRANCH_NAME]` nei loro workflow.

### Durante il Loop

Ogni agent:
1. `git checkout [BRANCH_NAME]` (gia sul branch)
2. `git pull origin [BRANCH_NAME]` (sincronizza)
3. _lavora, modifica file_
4. `git add -A`
5. `git commit -m "[keyword]"`
6. `git push origin [BRANCH_NAME]`

L'orchestrator tra un agent e l'altro:
1. `pull_branch()` — sincronizza il locale con origin
2. `get_last_commit_msg()` — legge il keyword dal commit

### Successo (merge)

```bash
git checkout main
git pull origin main --ff-only
git merge test-auto-20260131-221500 --no-ff -m "Merge test-auto-...: BMAD test OK"
git push origin main
git branch -d test-auto-20260131-221500           # cancella locale
git push origin --delete test-auto-20260131-221500 # cancella remoto
```

Il `--no-ff` (no fast-forward) crea un merge commit esplicito, mantenendo la storia del branch visibile nel log.

### Fallimento (max iterazioni)

Il branch **resta** su origin per analisi post-mortem. Lo sviluppatore puo:
- Ispezionare i commit del loop
- Leggere bugs.md e fixes-applied.md
- Decidere se continuare manualmente o cancellare

---

## 8. File di Comunicazione tra Agent

Gli agent comunicano tramite file nel repository (non tramite API o database):

```
test-results/
├── bugs.md                    ← QA → Dev (lista bug strutturata)
├── fixes-applied.md           ← Dev → QA (report fix applicati)
├── metrics.json               ← Orchestrator (metriche loop)
├── loop-report-*.md           ← Orchestrator (report finale)
└── playwright/
    ├── output.log             ← Output Playwright
    └── screenshots/           ← Screenshot su failure
```

### bugs.md (QA Agent → Dev Agent)

```markdown
# Bug Report BMAD - Iterazione 1

| Bug | File | Priorita | Descrizione |
|-----|------|----------|-------------|
| BUG-001 | src/services/auth.ts | ALTA | Login timeout |
| BUG-002 | src/components/Form.tsx | MEDIA | Validazione mancante |

### BUG-001: Login timeout
**File da modificare**: src/services/auth.ts
**Righe**: 34-42
**Requisito BMAD violato**: FR-003

// CODICE ATTUALE (problematico)
...

// FIX SUGGERITO
...
```

### fixes-applied.md (Dev Agent → QA Agent)

```markdown
# Fix Report BMAD - Iterazione 1

| Bug | Stato | Note |
|-----|-------|------|
| BUG-001 | Fixato | Aggiunto await |
| BUG-002 | Fixato | Validazione phone |

### Fix per BUG-001
**File**: src/services/auth.ts
**Pattern rispettato**: Async/Await (ADR-005)
...
```

---

## 9. Metriche e Reporting

### metrics.json (durante il loop)

```json
{
  "loop_id": "test-auto-20260131-221500",
  "start_time": "2026-01-31T21:15:00Z",
  "end_time": "2026-01-31T22:30:00Z",
  "config": {
    "qa_model": "qwen2.5-coder:32b",
    "qa_provider": "ollama-local",
    "dev_model": "claude-opus-4-5-20250514",
    "dev_provider": "anthropic-cloud",
    "max_iterations": 10
  },
  "iterations": [
    {
      "iteration": 1,
      "agent": "qa",
      "model": "qwen2.5-coder:32b",
      "provider": "ollama-local",
      "duration_s": 180,
      "exit_code": 0,
      "tests_passed": 5,
      "tests_failed": 3,
      "tests_total": 8
    },
    {
      "iteration": 1,
      "agent": "dev",
      "model": "claude-opus-4-5-20250514",
      "provider": "anthropic-cloud",
      "duration_s": 120,
      "exit_code": 0
    }
  ],
  "result": "SUCCESSO",
  "total_iterations": 3,
  "total_duration_s": 900
}
```

### compare-results.sh

Confronta metriche tra esecuzioni Docker (Haiku/Sonnet) e Locali (Ollama/Opus). Genera `test-results/comparison-report.md` con:
- Numero iterazioni per convergenza
- Tempo per agent
- Qualita test (passati/falliti per iterazione)
- Costo stimato

---

## 10. Configurazione BMAD Override

I repository possono personalizzare il comportamento tramite `.claude/test-auto-config.md`:

```markdown
## Keyword Commit

**Iniziale**: "fai test"
**Successo**: "ok"
**Bug trovati**: "bug da risolvere"
**Fix completati**: "test da realizzare"

## Modelli

### QA Agent
qwen2.5-coder:32b

### Dev Agent
claude-opus-4-5-20250514

## Limiti

**Max iterazioni**: 10
**Timeout agent (secondi)**: 900
```

Sia il monitor che l'orchestrator estraggono questi valori via regex dal markdown.

---

## 11. Specifiche E2E Test (Standard BMAD)

Le specifiche dei test sono in `.claude/e2e-tests/` nel repository:

```
.claude/e2e-tests/
├── config.json                              ← configurazione globale
├── E2E-001-registrazione-organizzazione.md  ← spec BMAD
├── E2E-002-login-telefono.md
├── E2E-003-inviti-collaboratori.md
├── E2E-004-gestione-stagioni.md
├── E2E-005-gestione-strutture.md
├── E2E-006-gestione-squadre.md
├── E2E-007-eventi-singoli.md
├── E2E-008-eventi-ricorrenti.md
├── E2E-009-permessi-ruolo.md
├── E2E-010-coach-freelance.md
├── E2E-011-isolamento-dati.md
└── E2E-012-calendario-vista.md
```

### config.json — Sorgente di Verita

```json
{
  "testUsers": {
    "owner":          { "phone": "+39000100001", "otp": "123456", "role": "owner",   "org": "roma" },
    "admin":          { "phone": "+39000100002", "otp": "123456", "role": "admin",   "org": "roma" },
    "coach":          { "phone": "+39000100003", "otp": "123456", "role": "coach",   "org": "roma" },
    "coach2":         { "phone": "+39000100004", "otp": "123456", "role": "coach",   "org": "roma" },
    "parent":         { "phone": "+39000100005", "otp": "123456", "role": "parent",  "org": "roma" },
    "ownerMilano":    { "phone": "+39000100006", "otp": "123456", "role": "owner",   "org": "milano" },
    "coachFreelance": { "phone": "+39000100007", "otp": "123456", "role": "coach",   "org": "freelance" }
  },
  "organizations": {
    "roma":      { "name": "ASD Roma Test", "type": "club" },
    "milano":    { "name": "ASD Milano Test", "type": "club" },
    "freelance": { "name": "Coach Freelance", "type": "freelance" }
  },
  "baseURL": "http://localhost:8081",
  "apiURL": "http://localhost:3001/api",
  "playwrightDir": "tests/e2e/playwright",
  "testTimeout": 60000,
  "navigationTimeout": 30000
}
```

### Formato Spec BMAD

Ogni file E2E-*.md segue questo formato:

```markdown
# E2E-NNN: Titolo del Test

## Priorita
CRITICA | ALTA | MEDIA | BASSA

## Precondizioni
- Dipende da E2E-001 (registrazione deve funzionare)
- Utente: owner (da config.json)
- Server backend attivo su :3001

## Steps

### Step 1: Titolo dello Step
**Azione**: Cosa deve fare il test (click, fill, navigate, etc.)
**Selettore**: `[data-testid="login-button"]` oppure `.login-form input[type="tel"]`
**Verifica**: L'elemento deve essere visibile / Il testo deve contenere "..."

### Step 2: ...
...

## Acceptance Criteria
- [ ] Login con telefono funziona
- [ ] OTP bypass accettato
- [ ] Redirect a dashboard dopo login

## Note per QA Agent
- Usare OTP 123456 per tutti gli utenti test
- Attenzione: la pagina usa React Native Web, i selettori data-testid sono preferibili
- Se il selettore suggerito non funziona, provare alternative
```

---

## 12. Struttura File Completa

```
Folder_DEV_agent/
├── start-loop.sh              ← MONITOR (polling git)
├── orchestrator.sh            ← ORCHESTRATOR (loop QA/Dev)
├── CLAUDE-QA-AGENT.md         ← Istruzioni QA Agent (Ollama)
├── claude.md                  ← Istruzioni Dev Agent (Cloud)
├── compare-results.sh         ← Confronto metriche Docker vs Locale
├── .monitor-state.json        ← Stato persistente del monitor
├── logs/
│   └── YYYYMMDD-HHMMSS/
│       ├── qa-agent-iter-1.log
│       ├── qa-agent-iter-2.log
│       ├── dev-agent-iter-1.log
│       ├── server-output.log
│       └── frontend-output.log
├── test-results/
│   ├── metrics.json
│   ├── comparison-report.md
│   └── loop-report-*.md
└── kickrlink---trainer-manager/    ← IL REPOSITORY
    ├── .claude/
    │   └── e2e-tests/
    │       ├── config.json
    │       └── E2E-*.md
    ├── docs/
    │   ├── architecture.md
    │   └── PRD.md
    ├── server/                     ← Backend (porta 3001)
    ├── app/                        ← Frontend Expo (porta 8081)
    ├── tests/
    │   └── e2e/
    │       └── playwright/         ← Test generati dal QA Agent
    │           └── *.spec.ts
    ├── test-results/
    │   ├── bugs.md                 ← QA Agent genera
    │   ├── fixes-applied.md        ← Dev Agent genera
    │   └── playwright/
    │       ├── output.log
    │       └── screenshots/
    └── playwright.config.ts
```

---

## 13. Come Avviare

```bash
# 1. Assicurarsi che Ollama sia in esecuzione
ollama serve                    # in un terminale separato

# 2. Impostare API key Anthropic
export ANTHROPIC_API_KEY="sk-ant-..."

# 3. Avviare il monitor
cd /Users/maxgiu/Git_progetti/Folder_DEV_agent
./start-loop.sh

# Oppure in tmux (background)
tmux new-session -d -s bmad './start-loop.sh'
```

### Come Triggerare il Loop

Da qualsiasi macchina con accesso al repo:

```bash
cd kickrlink---trainer-manager
git add -A
git commit -m "fai test - descrizione delle modifiche"
git push origin main
```

Il monitor rileva il commit entro 30 secondi e avvia il loop.

### Come Monitorare

```bash
# Vedere output live (se in tmux)
tmux attach -t bmad

# Vedere log degli agent
tail -f Folder_DEV_agent/logs/*/qa-agent-iter-*.log
tail -f Folder_DEV_agent/logs/*/dev-agent-iter-*.log

# Vedere commit history del branch di test
cd kickrlink---trainer-manager
git log --oneline --all --graph

# Vedere metriche
cat Folder_DEV_agent/test-results/metrics.json | python3 -m json.tool
```

---

## 14. Confronto Docker vs Locale

| Aspetto | Docker | Locale |
|---------|--------|--------|
| **QA Agent** | Sonnet (API cloud) | qwen2.5-coder:32b (Ollama) |
| **Dev Agent** | Opus 4.5 (API cloud) | Opus 4.5 (API cloud) |
| **Costo QA** | Pay-per-use | Zero (locale) |
| **Monitor** | Node.js (polling-monitor.js) | Bash (start-loop.sh) |
| **Orchestrator** | Node.js HTTP server (:3456) | Bash script |
| **Comunicazione Monitor↔Orchestrator** | HTTP POST /trigger | Chiamata diretta script |
| **Ambienti** | Container Docker isolati | Stesso host, env vars switch |
| **Servizi (backend/frontend)** | Dentro i container | Processi locali |
| **Branch** | Push su origin, merge su successo | Push su origin, merge su successo |
| **Notifiche** | Slack webhook | Solo log locale |
| **Metriche** | Non strutturate | metrics.json + comparison report |
