---
name: e2e-test
description: "Esegue test E2E usando Claude Code con browser automation (Chrome)"
version: 0.1.0
---

# Scopo
Eseguire test End-to-End su applicazioni web usando Claude Code e l'estensione Claude in Chrome.

# Quando usarla
- Test di flussi utente completi (login, registrazione, checkout, form)
- Verifica visuale di pagine web
- Test di regressione UI

# Prerequisiti
1. Claude Code installato (`claude` CLI disponibile)
2. Estensione "Claude in Chrome" installata e attiva
3. Chrome aperto con l'estensione connessa

# Procedura per eseguire un test

## 1. Formato scenario test
Ogni test è definito in un file `.md` con questa struttura:

```markdown
# Test: [Nome Test]

## URL
https://example.com/pagina

## Steps
1. [Azione]: [Dettaglio]
2. [Azione]: [Dettaglio]

## Verifica
- [ ] [Cosa deve essere vero alla fine]
```

## 2. Comando per eseguire singolo test
```bash
claude -p "Esegui il test E2E descritto in tests/[nome-test].md.
Apri Chrome, segui ogni step, verifica i risultati.
Riporta PASS o FAIL con screenshot se fallisce."
```

## 3. Comando per eseguire tutti i test
```bash
claude -p "Leggi tutti i file in tests/*.md ed esegui ogni test E2E in sequenza.
Per ogni test riporta: nome, PASS/FAIL, eventuali errori.
Alla fine genera un report summary."
```

# Azioni browser disponibili
- `navigate`: vai a URL
- `click`: clicca elemento (per testo, ruolo, o coordinate)
- `type`: inserisci testo in input
- `screenshot`: cattura schermata
- `read_page`: leggi contenuto pagina
- `find`: trova elementi per descrizione
- `wait`: attendi N secondi

# Output atteso
- PASS/FAIL per ogni test
- Screenshot in caso di fallimento
- Report finale con summary

# Sicurezza
- Non inserire credenziali reali di produzione
- Usa ambiente di staging/test
- Non eseguire azioni distruttive (delete account, etc.) senza conferma
