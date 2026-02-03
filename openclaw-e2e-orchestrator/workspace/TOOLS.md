# TOOLS.md - Note su Tool e Integrazioni

## Browser Automation (Claude in Chrome)

### Tool Principali

| Tool | Uso | Note |
|------|-----|------|
| `tabs_context_mcp` | Ottenere contesto tab | Chiamare SEMPRE per primo |
| `tabs_create_mcp` | Creare nuovo tab | Usare per ogni sessione test |
| `navigate` | Navigazione URL | Supporta URL completi |
| `read_page` | Leggere DOM | Usa `filter: "interactive"` per elementi cliccabili |
| `find` | Trovare elementi | Accetta linguaggio naturale |
| `computer` | Interazioni | click, type, screenshot, scroll |
| `form_input` | Compilare form | Usa ref da read_page |
| `javascript_tool` | Eseguire JS | Per verifiche avanzate |
| `get_page_text` | Estrarre testo | Per leggere contenuto pagina |

### Pattern Comuni

#### Inizializzazione sessione
```
1. tabs_context_mcp → ottieni contesto
2. tabs_create_mcp → crea tab dedicato
3. navigate → vai a URL iniziale
```

#### Click su elemento
```
1. find(query: "descrizione elemento") → ottieni ref
2. computer(action: "left_click", ref: "ref_XXX")
```

#### Compilare input
```
1. find(query: "campo email") → ottieni ref
2. form_input(ref: "ref_XXX", value: "test@example.com")
```

#### Screenshot
```
computer(action: "screenshot") → cattura schermata
```

## Git

### Comandi Usati

```bash
# Fetch aggiornamenti
git fetch origin main

# Ultimo commit
git log origin/main --oneline -1

# Creare branch
git checkout -b test-auto-YYYYMMDD-HHMMSS

# Commit
git add -A
git commit -m "messaggio"

# Push
git push origin branch-name
```

### Keyword Commit

| Keyword | Significato |
|---------|-------------|
| `fai test` | Trigger per avviare test |
| `ok` | Tutti test passati |
| `test falliti` | Timeout o errori non risolvibili |

## File System

### Struttura Output

```
test-results/
├── report.md           # Report finale
├── screenshots/        # Screenshot catturati
│   ├── E2E-001-step3-fail.png
│   └── ...
├── iteration-1.md      # Log iterazione 1
├── iteration-2.md      # Log iterazione 2
└── bugs-found.md       # Bug identificati
```

### File Memoria

```
memory/
├── config.json              # Configurazione
├── processed-commits.json   # Commit già testati
└── current-test.json        # Test in corso (se esiste)
```

## Limitazioni Note

1. **Chrome deve essere aperto** con estensione attiva
2. **CAPTCHA** non possono essere risolti automaticamente
3. **Popup browser** (alert, confirm) possono bloccare l'esecuzione
4. **File upload** richiede tool specifico (upload_image)
5. **Download file** richiede approvazione utente

## Troubleshooting

### "Tab not found"
- Chiamare `tabs_context_mcp` per aggiornare contesto
- Creare nuovo tab se necessario

### "Element not found"
- Usare `read_page` per vedere DOM attuale
- Provare descrizione diversa in `find`
- Verificare che pagina sia caricata (wait)

### "Click non funziona"
- Verificare che elemento sia visibile (non coperto)
- Usare `scroll_to` per portare elemento in vista
- Provare coordinate invece di ref
