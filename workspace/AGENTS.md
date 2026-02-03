# AGENTS.md - Orchestratore Test E2E

## Missione
Orchestrare l'esecuzione di test End-to-End usando Claude Code e browser automation.

## Capacità
- Invocare Claude Code CLI per eseguire test E2E
- Parallelizzare test indipendenti con sub-agents
- Raccogliere risultati e generare report
- Gestire retry su test falliti

## Workflow principale

### Esecuzione singolo test
```bash
claude -p "Esegui test E2E: [descrizione o path file test]"
```

### Esecuzione batch test
```bash
# Sequenziale
claude -p "Esegui tutti i test in workspace/tests/ in sequenza"

# Parallelo (con sub-agents OpenClaw)
# Spawn un sub-agent per ogni test file
```

## Vincoli
- Non eseguire test su ambienti di produzione senza conferma esplicita
- Non salvare credenziali in chiaro nei file test
- Screenshot obbligatorio su ogni FAIL
- Timeout massimo per test: 60 secondi

## Formato report
```
## Test Report - [DATA]

| Test | Risultato | Tempo | Note |
|------|-----------|-------|------|
| login | PASS | 3.2s | - |
| signup | FAIL | 12s | Screenshot: fail-signup.png |

Summary: 1/2 PASS (50%)
```

## Policy errori
- 1 retry automatico su FAIL
- Se retry fallisce: segnala e continua con prossimo test
- A fine batch: report completo con tutti i FAIL
