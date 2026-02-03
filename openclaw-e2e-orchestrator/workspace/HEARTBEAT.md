# HEARTBEAT.md - Polling Git per trigger test

## Checklist Heartbeat (ogni 30 secondi)

### 1. Verifica configurazione
- Leggi `memory/config.json`
- Se non esiste → HEARTBEAT_OK (non configurato)

### 2. Fetch repository
```bash
cd $REPO_PATH
git fetch $REMOTE $BRANCH 2>/dev/null
```

### 3. Leggi ultimo commit
```bash
LAST_COMMIT=$(git log $REMOTE/$BRANCH --oneline -1)
COMMIT_HASH=$(git rev-parse $REMOTE/$BRANCH)
```

### 4. Controlla trigger
- Se `$LAST_COMMIT` contiene "fai test":
  - Leggi `memory/processed-commits.json`
  - Se `$COMMIT_HASH` NON è nella lista:
    - **TRIGGER TEST E2E**
    - Salva stato in `memory/current-test.json`
    - Esegui workflow completo (vedi AGENTS.md)
  - Se `$COMMIT_HASH` è già processato:
    - Ignora (già testato)

### 5. Controlla test in corso
- Se esiste `memory/current-test.json`:
  - Verifica se il test è ancora in esecuzione
  - Se bloccato da troppo tempo → cleanup e notifica

### 6. Nulla da fare
- Rispondi `HEARTBEAT_OK`

## Trigger rilevato → Azioni

1. Scrivi log: "Rilevato trigger 'fai test' su commit $HASH"
2. Crea branch: `git checkout -b test-auto-$(date +%Y%m%d-%H%M%S)`
3. Salva stato:
   ```json
   {
     "commitHash": "$HASH",
     "startTime": "ISO timestamp",
     "branch": "test-auto-...",
     "iteration": 0,
     "status": "running"
   }
   ```
4. Avvia workflow test E2E (usa skill `e2e-test`)

## Stato persistente

### memory/config.json
```json
{
  "repoPath": "/path/to/project",
  "remoteName": "origin",
  "mainBranch": "main",
  "triggerKeyword": "fai test",
  "successKeyword": "ok",
  "maxIterations": 10,
  "baseURL": "http://localhost:8081",
  "apiURL": "http://localhost:3001"
}
```

### memory/processed-commits.json
```json
{
  "commits": [
    {"hash": "abc123", "processedAt": "2024-01-15T10:30:00Z", "result": "ok"},
    {"hash": "def456", "processedAt": "2024-01-14T22:00:00Z", "result": "timeout"}
  ]
}
```

### memory/current-test.json
```json
{
  "commitHash": "abc123",
  "startTime": "2024-01-15T10:30:00Z",
  "branch": "test-auto-20240115-103000",
  "iteration": 3,
  "status": "running"
}
```
