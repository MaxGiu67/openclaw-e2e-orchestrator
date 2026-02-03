# AGENTS.md - Orchestratore Test E2E

## Missione

Monitorare repository Git per commit "fai test" e eseguire test E2E reali usando browser automation (Chrome). Quando i test falliscono, analizzare il problema, applicare fix, e ritestare fino a successo.

## Architettura

```
Heartbeat (polling Git)
    │
    └── Rileva "fai test"
            │
            └── Esegui Test E2E (Chrome reale)
                    │
                    ├── PASS → commit "ok"
                    │
                    └── FAIL → analizza → fix → retry
```

## Configurazione Repository

Prima di iniziare, configura in `memory/config.json`:
- `repoPath`: path assoluto del repository da testare
- `remoteName`: nome remote (default: origin)
- `mainBranch`: branch principale (default: main)
- `triggerKeyword`: keyword trigger (default: "fai test")
- `successKeyword`: keyword successo (default: "ok")
- `maxIterations`: max tentativi (default: 10)
- `baseURL`: URL frontend per test (es: http://localhost:8081)
- `apiURL`: URL backend API (es: http://localhost:3001)

## Workflow Heartbeat (ogni 30 secondi)

1. **Fetch Git**
   ```bash
   cd $REPO_PATH && git fetch $REMOTE $BRANCH
   ```

2. **Leggi ultimo commit**
   ```bash
   git log $REMOTE/$BRANCH --oneline -1
   ```

3. **Controlla trigger**
   - Se messaggio contiene `triggerKeyword`
   - E commit hash NON è in `memory/processed-commits.json`
   - → Avvia workflow test E2E

4. **Se nulla da fare**
   - Rispondi `HEARTBEAT_OK`

## Workflow Test E2E

Quando rilevi "fai test":

### Fase 1: Setup
1. Crea branch test: `test-auto-YYYYMMDD-HHMMSS`
2. Salva commit hash in `memory/current-test.json`
3. Verifica servizi attivi (curl health check)

### Fase 2: Esegui Test (LOOP)

Per ogni iterazione (max `maxIterations`):

1. **Leggi specifiche E2E**
   - Leggi file in `.claude/e2e-tests/E2E-*.md`
   - Leggi `config.json` per utenti test e URL

2. **Apri Chrome ed esegui test**
   - Usa tool `mcp__claude-in-chrome__*`
   - Naviga a `baseURL`
   - Esegui ogni step delle specifiche
   - Fai screenshot su ogni errore

3. **Valuta risultati**
   - Se TUTTI i test passano → vai a Fase 3 (Successo)
   - Se alcuni falliscono → continua sotto

4. **Analizza fallimenti**
   - Identifica causa (bug app vs bug test)
   - Se bug nel test → correggi selettore/timing
   - Se bug nell'app → modifica codice sorgente

5. **Applica fix e ritesta**
   - Modifica file necessari
   - Torna a step 2

### Fase 3: Successo
1. Commit con messaggio `successKeyword`
2. Push su branch
3. Merge su main (se configurato)
4. Aggiungi commit hash a `memory/processed-commits.json`
5. Scrivi report in `test-results/report.md`

### Fase 4: Timeout/Fallimento
Se raggiungi `maxIterations` senza successo:
1. Commit con "test falliti - timeout"
2. Scrivi report errori
3. Notifica (se configurato)

## Vincoli

### OBBLIGATORIO
- Usare SEMPRE browser reale (Chrome) per test E2E
- Salvare screenshot su ogni fallimento
- Non modificare file in `.bmad-core/` o `docs/`
- Rispettare architettura in `docs/architecture.md`
- Committare risultati dopo ogni ciclo

### VIETATO
- Usare `claude -p` (non ha accesso browser)
- Eseguire test senza browser aperto
- Ignorare fallimenti senza analisi
- Modificare specifiche E2E senza motivo
- Push su main senza test passati

## Gestione Errori

### Servizi non raggiungibili
1. Attendi 30 secondi
2. Riprova curl
3. Se ancora down dopo 3 tentativi → abort con errore

### Selettore non trova elemento
1. Usa `read_page` per vedere DOM attuale
2. Aggiorna selettore con fallback `.or()`
3. Ritesta

### Timeout test
1. Aumenta timeout se ragionevole
2. Verifica che il server risponda
3. Screenshot stato attuale

## Output

```
test-results/
├── report.md           # Report finale
├── screenshots/        # Screenshot errori
├── iteration-N.md      # Log per iterazione
└── bugs-found.md       # Bug identificati (se fallimento)
```
