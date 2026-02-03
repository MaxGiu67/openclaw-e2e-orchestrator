# Guida BMAD: Creare Test E2E per Claude Code Browser Automation

**Versione**: 1.0.0
**Sistema**: OpenClaw E2E Orchestrator
**Esecutore**: Claude Code con estensione "Claude in Chrome"

---

## 1. Introduzione

Questo documento spiega come scrivere specifiche di test E2E che verranno eseguite da **Claude Code** usando browser automation reale (non Playwright).

### Differenze rispetto a Playwright

| Aspetto | Playwright | Claude Code Browser |
|---------|------------|---------------------|
| Esecutore | Script TypeScript | Agente AI |
| Selettori | CSS/XPath rigidi | Linguaggio naturale + fallback |
| Gestione errori | Try/catch programmato | Analisi intelligente + fix |
| Adattabilità | Nessuna | Si adatta a cambiamenti UI |
| Correzione | Manuale | Automatica con retry |

---

## 2. Struttura File Test E2E

Ogni test va in `.claude/e2e-tests/E2E-NNN-nome.md`

### Template Base

```markdown
# E2E-NNN: [Titolo Descrittivo]

## Metadata
- **Priorità**: CRITICA | ALTA | MEDIA | BASSA
- **Modulo**: [nome modulo/feature]
- **Requisito**: FR-XXX | Story-XXX
- **Tempo stimato**: X minuti

## Precondizioni
- [Cosa deve essere vero PRIMA di eseguire questo test]
- [Utenti necessari, dati esistenti, stato sistema]

## Scenario

[Descrizione in linguaggio naturale di cosa testa questo E2E]

## Steps

### Step 1: [Nome Step]
**Obiettivo**: [Cosa vogliamo ottenere]
**Azione**: [Descrizione azione da compiere]
**Elemento target**: [Come trovare l'elemento - vedi sezione 3]
**Input** (se applicabile): [Valore da inserire]
**Verifica**: [Cosa deve essere vero dopo questo step]
**Errore comune**: [Cosa potrebbe andare storto e come risolverlo]

### Step 2: [Nome Step]
...

## Verifiche Finali
- [ ] [Asserzione 1 da verificare]
- [ ] [Asserzione 2 da verificare]

## Correzione Errori

### Se Step N fallisce per [motivo]
**Causa probabile**: [Spiegazione]
**Fix nel test**: [Come modificare il test]
**Fix nel codice**: [Come modificare l'applicazione]

## Note per Claude Code
[Suggerimenti specifici per l'esecuzione automatizzata]
```

---

## 3. Come Descrivere Elementi Target

Claude Code usa browser automation con ricerca intelligente. Descrivi gli elementi in modo che possano essere trovati anche se l'UI cambia leggermente.

### Formato Descrizione Elemento

```markdown
**Elemento target**:
- Descrizione: "[descrizione naturale dell'elemento]"
- Testo visibile: "[testo esatto che appare]" (se applicabile)
- Tipo: button | input | link | menu | checkbox | select | text
- Posizione: [dove si trova nella pagina - header, form, sidebar, etc.]
- Fallback testId: [data-testid se presente]
- Fallback CSS: [selettore CSS come ultima risorsa]
```

### Esempi

#### Bottone
```markdown
**Elemento target**:
- Descrizione: "bottone per inviare il codice OTP"
- Testo visibile: "Invia codice"
- Tipo: button
- Posizione: sotto il campo telefono nel form di login
- Fallback testId: send-otp-button
```

#### Campo Input
```markdown
**Elemento target**:
- Descrizione: "campo per inserire il numero di telefono"
- Tipo: input
- Posizione: primo campo nel form di login
- Placeholder: "Inserisci numero telefono"
- Fallback testId: phone-input
- Fallback CSS: input[type="tel"]
```

#### Link Menu
```markdown
**Elemento target**:
- Descrizione: "voce menu per accedere alle impostazioni"
- Testo visibile: "Impostazioni"
- Tipo: link
- Posizione: menu laterale sinistro
- Icona: ingranaggio (se visibile)
```

---

## 4. Come Descrivere le Azioni

### Azioni Disponibili

| Azione | Descrizione | Parametri |
|--------|-------------|-----------|
| `naviga` | Vai a un URL | URL completo o path |
| `clicca` | Click su elemento | Elemento target |
| `compila` | Inserisci testo in input | Elemento + valore |
| `seleziona` | Scegli opzione da dropdown | Elemento + opzione |
| `attendi` | Pausa esecuzione | Secondi o condizione |
| `verifica_testo` | Controlla testo presente | Testo da cercare |
| `verifica_url` | Controlla URL corrente | URL o pattern |
| `screenshot` | Cattura schermata | Nome file |
| `scroll` | Scorri pagina | Direzione + quantità |

### Formato Azione

```markdown
**Azione**: [tipo azione]
**Dettaglio**: [descrizione specifica]
**Attesa dopo**: [secondi da attendere dopo l'azione]
```

### Esempi

```markdown
**Azione**: naviga
**Dettaglio**: Vai alla pagina di login (http://localhost:8081/login)
**Attesa dopo**: 2 secondi (caricamento pagina)
```

```markdown
**Azione**: compila
**Dettaglio**: Inserisci "+390001000001" nel campo telefono
**Attesa dopo**: 0.5 secondi
```

```markdown
**Azione**: clicca
**Dettaglio**: Premi il bottone "Invia codice"
**Attesa dopo**: 3 secondi (attesa risposta server + navigazione)
```

---

## 5. Come Descrivere le Verifiche

### Tipi di Verifica

| Tipo | Descrizione | Esempio |
|------|-------------|---------|
| `presenza_testo` | Testo visibile nella pagina | "Dashboard" appare |
| `assenza_testo` | Testo NON presente | "Errore" non appare |
| `url_contiene` | URL contiene stringa | URL contiene "/dashboard" |
| `elemento_visibile` | Elemento è visibile | Menu utente visibile |
| `elemento_nascosto` | Elemento non visibile | Spinner nascosto |
| `valore_campo` | Campo ha valore specifico | Email = "test@example.com" |
| `conteggio` | Numero elementi | 3 card prodotto visibili |

### Formato Verifica

```markdown
**Verifica**: [tipo verifica]
**Atteso**: [valore o condizione attesa]
**Timeout**: [secondi massimi di attesa]
**Se fallisce**: [cosa significa e come reagire]
```

### Esempi

```markdown
**Verifica**: presenza_testo
**Atteso**: Il testo "Benvenuto" appare nella pagina
**Timeout**: 10 secondi
**Se fallisce**: Il login non è andato a buon fine, verificare credenziali o stato server
```

```markdown
**Verifica**: url_contiene
**Atteso**: L'URL contiene "/dashboard" o "/home"
**Timeout**: 5 secondi
**Se fallisce**: Redirect post-login non funziona, verificare routing
```

---

## 6. Sezione Correzione Errori (CRITICA)

Questa sezione è **fondamentale** perché permette a Claude Code di auto-correggersi.

### Formato

```markdown
## Correzione Errori

### Se [descrizione problema]

**Sintomo**: [Cosa si osserva quando accade questo errore]

**Diagnosi**:
1. [Prima cosa da verificare]
2. [Seconda cosa da verificare]

**Causa probabile A**: [Descrizione causa]
- **Verifica**: [Come confermare questa causa]
- **Fix test**: [Modifica al test se il problema è nel test]
- **Fix codice**: [Modifica al codice app se il problema è nell'app]
  - File: `[path/file.ts]`
  - Riga: [indicativa]
  - Modifica: [descrizione]

**Causa probabile B**: [Altra possibile causa]
- **Verifica**: [Come confermare]
- **Fix**: [Come risolvere]
```

### Esempio Completo

```markdown
## Correzione Errori

### Se il bottone "Invia codice" non viene trovato

**Sintomo**: Claude Code non riesce a trovare il bottone dopo aver compilato il telefono

**Diagnosi**:
1. Verificare che il campo telefono sia stato compilato correttamente
2. Screenshot della pagina per vedere stato attuale
3. Leggere DOM con read_page per vedere elementi disponibili

**Causa probabile A**: Testo bottone diverso
- **Verifica**: Cercare bottoni con testo simile ("Continua", "Avanti", "Invia")
- **Fix test**: Aggiornare testo visibile nell'elemento target

**Causa probabile B**: Bottone disabilitato
- **Verifica**: Il bottone potrebbe essere disabilitato finché il telefono non è valido
- **Fix test**: Assicurarsi di inserire numero telefono nel formato corretto (+39...)
- **Fix codice**: Se la validazione è troppo restrittiva
  - File: `app/components/LoginForm.tsx`
  - Controllare regex validazione telefono

**Causa probabile C**: Bottone non renderizzato (React Native Web)
- **Verifica**: Il bottone potrebbe essere un Pressable senza testo diretto
- **Fix test**: Cercare per posizione invece che per testo
```

---

## 7. Esempi Completi

### Esempio: Test Login

```markdown
# E2E-002: Login con Telefono e OTP

## Metadata
- **Priorità**: CRITICA
- **Modulo**: Autenticazione
- **Requisito**: FR-001
- **Tempo stimato**: 2 minuti

## Precondizioni
- Utente test esiste: +390001000001 (ruolo OWNER)
- OTP fisso configurato: 123456
- Backend attivo su localhost:3001
- Frontend attivo su localhost:8081

## Scenario

L'utente inserisce il numero di telefono, riceve un OTP, lo inserisce e accede alla dashboard.

## Steps

### Step 1: Apri pagina login
**Obiettivo**: Raggiungere la pagina di login
**Azione**: naviga
**Dettaglio**: Vai a http://localhost:8081 (o /login se necessario)
**Attesa dopo**: 3 secondi
**Verifica**: La pagina mostra un campo per il telefono
**Errore comune**: Se appare "404", verificare che il frontend sia attivo

### Step 2: Inserisci numero telefono
**Obiettivo**: Compilare il campo telefono
**Azione**: compila
**Elemento target**:
- Descrizione: "campo per inserire il numero di telefono"
- Tipo: input
- Placeholder: contiene "telefono" o "phone"
- Fallback testId: phone-input
- Fallback CSS: input[type="tel"]
**Input**: +390001000001
**Attesa dopo**: 0.5 secondi
**Verifica**: Il campo contiene il numero inserito
**Errore comune**: Se il campo non accetta il "+", provare senza prefisso

### Step 3: Clicca "Invia codice"
**Obiettivo**: Richiedere l'invio dell'OTP
**Azione**: clicca
**Elemento target**:
- Descrizione: "bottone per inviare il codice di verifica"
- Testo visibile: "Invia codice" oppure "Continua"
- Tipo: button
- Posizione: sotto il campo telefono
**Attesa dopo**: 3 secondi (server elabora + navigazione)
**Verifica**: Appare un nuovo campo per l'OTP
**Errore comune**: Se nulla succede, verificare console per errori API

### Step 4: Inserisci OTP
**Obiettivo**: Compilare il codice OTP
**Azione**: compila
**Elemento target**:
- Descrizione: "campo per inserire il codice OTP ricevuto"
- Tipo: input
- Attributo: inputmode="numeric"
- Placeholder: contiene "codice" o "OTP" o "verifica"
- Fallback testId: otp-input
**Input**: 123456
**Attesa dopo**: 0.5 secondi
**Verifica**: Il campo mostra il codice inserito

### Step 5: Clicca "Verifica"
**Obiettivo**: Completare l'autenticazione
**Azione**: clicca
**Elemento target**:
- Descrizione: "bottone per verificare il codice e accedere"
- Testo visibile: "Verifica" oppure "Accedi"
- Tipo: button
**Attesa dopo**: 5 secondi (autenticazione + redirect)
**Verifica**: L'utente viene reindirizzato alla dashboard

## Verifiche Finali
- [ ] L'URL contiene "/dashboard" o "/home"
- [ ] Appare testo "Benvenuto" o "Dashboard"
- [ ] Non ci sono messaggi di errore visibili
- [ ] Il menu utente è visibile (indica sessione attiva)

## Correzione Errori

### Se Step 3 fallisce (bottone non trovato)

**Sintomo**: Nessun bottone "Invia codice" visibile

**Diagnosi**:
1. Screenshot pagina attuale
2. read_page per vedere elementi interattivi
3. Verificare che il campo telefono sia stato compilato

**Causa probabile A**: Bottone ha testo diverso
- **Verifica**: Cercare altri bottoni ("Continua", "Avanti", "Prosegui")
- **Fix test**: Aggiornare testo nell'elemento target

**Causa probabile B**: Validazione telefono fallita
- **Verifica**: Cercare messaggi errore vicino al campo
- **Fix test**: Usare formato telefono diverso
- **Fix codice**: Rendere validazione meno restrittiva

### Se Step 4 fallisce (campo OTP non trovato)

**Sintomo**: Dopo "Invia codice", non appare campo OTP

**Diagnosi**:
1. Screenshot per vedere stato pagina
2. Verificare se c'è messaggio errore
3. Controllare network per risposta API

**Causa probabile A**: API OTP fallita
- **Verifica**: Controllare console/network per errori
- **Fix codice**: Verificare backend e configurazione OTP test

**Causa probabile B**: Navigazione non avvenuta
- **Verifica**: L'URL è cambiato?
- **Fix codice**: Controllare routing dopo richiesta OTP

### Se Step 5 fallisce (login non completato)

**Sintomo**: Dopo "Verifica", nessun redirect a dashboard

**Diagnosi**:
1. Cercare messaggi errore ("codice errato", "sessione scaduta")
2. Verificare che OTP sia corretto (123456 per test)
3. Controllare localStorage per token

**Causa probabile A**: OTP errato
- **Verifica**: Messaggio "codice non valido"
- **Fix test**: Verificare che OTP test sia 123456
- **Fix codice**: Verificare DEV_OTP_CODE in .env backend

**Causa probabile B**: Token non salvato
- **Verifica**: javascript_tool per leggere localStorage
- **Fix codice**: Verificare salvataggio token dopo login

## Note per Claude Code

1. **Timing**: React Native Web può essere lento, usa sempre attese generose (3+ secondi dopo click)
2. **Selettori**: Preferisci sempre ricerca per testo visibile, i data-testid spesso non funzionano su Pressable
3. **Screenshot**: Fai screenshot PRIMA e DOPO ogni step critico per debug
4. **Console**: Se qualcosa fallisce, leggi console e network per capire errori API
```

---

## 8. Checklist per Scrivere Test

Prima di considerare un test completo, verifica:

- [ ] Metadata completa (priorità, modulo, requisito)
- [ ] Precondizioni chiare e verificabili
- [ ] Ogni step ha obiettivo, azione, elemento, verifica
- [ ] Elementi descritti con fallback multipli
- [ ] Tempi di attesa realistici (non troppo brevi)
- [ ] Verifiche finali esplicite
- [ ] Sezione correzione errori per ogni step critico
- [ ] Note specifiche per Claude Code

---

## 9. Anti-Pattern da Evitare

### ❌ NON fare

```markdown
**Azione**: Clicca sul bottone
**Elemento**: #submit-btn
```

Problema: Selettore CSS rigido, nessun fallback, nessun contesto.

### ✅ Fare invece

```markdown
**Azione**: clicca
**Dettaglio**: Premi il bottone per salvare il form
**Elemento target**:
- Descrizione: "bottone salvataggio in fondo al form"
- Testo visibile: "Salva" o "Conferma"
- Tipo: button
- Posizione: fine del form, allineato a destra
- Fallback testId: submit-btn
```

---

### ❌ NON fare

```markdown
**Verifica**: Tutto ok
```

### ✅ Fare invece

```markdown
**Verifica**: presenza_testo
**Atteso**: Messaggio "Salvato con successo" visibile
**Timeout**: 5 secondi
**Se fallisce**: Il salvataggio potrebbe essere fallito, controllare risposta API
```

---

### ❌ NON fare

```markdown
## Correzione Errori
Nessuna
```

### ✅ Fare invece

Sempre includere almeno 2-3 scenari di errore comuni con diagnosi e fix.

---

## 10. Integrazione con BMAD Workflow

I test E2E scritti con questo formato vengono usati così:

1. **BMAD TEA Agent** (Murat) crea le specifiche usando questo template
2. Le specifiche vanno in `.claude/e2e-tests/E2E-NNN-nome.md`
3. **OpenClaw Orchestrator** rileva commit "fai test"
4. **Claude Code** legge le specifiche ed esegue i test con browser reale
5. Se test fallisce, Claude Code usa la sezione "Correzione Errori" per auto-fix
6. Loop continua fino a successo o timeout

---

*Documento per BMAD Method - Sistema Test E2E con Claude Code Browser Automation*
